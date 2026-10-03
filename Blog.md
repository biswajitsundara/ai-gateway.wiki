## Core Features

## 1. Credential management

You don't want to hand out real model API keys to every team - one accidental commit to a public repo, and the blast radius is your entire application, not just that team's slice of it.

Instead, the AI Gateway holds the actual provider credentials centrally. Teams get virtual keys instead - scoped, revocable, and mapped to the real credentials behind the scenes. Teams call the gateway using their virtual key and never see the underlying API key at all.

```yaml
general_settings:
  master_key: "os.environ/LITELLM_MASTER_KEY" # Root admin credential for the gateway

database_url: "postgresql://user:password@localhost:5432/litellm_db"

model_list:
  # The gateway securely holds the high-privilege OpenAI key here
  - model_name: "agent-frontier"
    litellm_params:
      model: "openai/gpt-4o"
      api_key: "os.environ/OPENAI_API_KEY"

  # The gateway securely holds the Anthropic key here
  - model_name: "agent-worker"
    litellm_params:
      model: "anthropic/claude-3-5-sonnet-20241022"
      api_key: "os.environ/ANTHROPIC_API_KEY"
```
These are usually called from CI/CD or other apps providing the master key
```console
curl --location 'http://localhost:4000/key/generate' \
--header 'Authorization: Bearer <MASTER_KEY>' \
--header 'Content-Type: application/json' \
--data '{
    "team_id": "engineering-team-delta",
    "models": ["agent-frontier", "agent-worker"],
    "max_budget": 100.0,
    "duration": "30d",
    "metadata": {
        "description": "Scoped key for Delta team autonomous agents"
    }
}'
```
The response comes
```json
{
    "key": "sk-abc123XYZ...",
    "key_name": "sk-...XYZ",
    "expires": "2026-10-21T00:00:00.000Z",
    "team_id": "engineering-team-delta",
    "max_budget": 100.0,
    "models": ["agent-frontier", "agent-worker"],
    "spend": 0.0,
    "user_id": null,
    "metadata": {
        "description": "Scoped key for Delta team autonomous agents"
    },
    "created_at": "2026-09-21T00:00:00.000Z"
}
```
```python
# Agent code
import os
from openai import OpenAI

# The agent authenticates using its isolated virtual key, pointing to the gateway
client = OpenAI(
    api_key=os.environ.get("TEAM_VIRTUAL_KEY", "sk-1234abcd..."),
    base_url=os.environ.get("AI_GATEWAY_BASE_URL", "http://localhost:4000/v1")
)

def run_agent_task(prompt: str):
    """
    Executes a standard model call through the gateway. 
    The gateway handles proxying and authenticates with the real provider key behind the scenes.
    """
    response = client.chat.completions.create(
        model="agent-frontier",
        messages=[
            {"role": "system", "content": "You are a secure production agent."},
            {"role": "user", "content": prompt}
        ]
    )
    return response.choices[0].message.content

if __name__ == "__main__":
    output = run_agent_task("Initialize system parameters.")
    print("Agent Output:", output)
```

## 2. Rate Limiting

Credential isolation solves who can call a model. Rate limiting solves how much they can call it.

Now imagine you have 10 agents running in production. One agent gets stuck in a retry loop or sends an unexpectedly large context to the LLM. If all 10 agents share the same usage limit, that single misbehaving agent can consume the available capacity, causing the other nine agents to be throttled or blocked.

One bad agent shouldn’t be able to take down everyone else.

Virtual keys make this easier to manage. An AI Gateway can associate each team or agent with its own virtual key and enforce separate limits - requests per minute, tokens per minute, or even a monthly spending cap.

Before a request reaches the LLM provider, the gateway checks the key's policy. If one team hits its limit, its requests can be throttled or blocked, while other teams continue operating normally.

This creates isolation at the AI traffic layer - a single misbehaving agent doesn't consume the capacity of everyone else.


## 3. Usage Cost Tracking

Without an AI Gateway, you have no idea who's spending what. The bill arrives as one number, and figuring out which team, feature, or agent caused it means digging through logs after the fact.

With virtual keys already in place, this comes for free: every request is tagged to the team that made it. You get a clear breakdown — tokens used, cost incurred, and which model was called - per team, without any extra instrumentation.


## 4. Guardrails

A request sent to an LLM might contain a prompt-injection attempt or another attack that you want to block. And sometimes the request itself is harmless, but the response contains names, addresses, SSNs, credit card numbers, or other sensitive information that shouldn't be exposed.

An AI Gateway handles this in three ways:

    Basic guardrails - applied to both requests and responses. These can detect keywords, patterns, or sensitive data and either reject the request/response or mask the data before it moves further.

    Moderation endpoints - intercept prompts and responses to detect and block harmful content before it reaches the LLM or the user, through a unified API route like /v1/moderations.

    Advanced guardrails - custom logic built for your domain, either hand-coded or a small model trained on your own examples. For example, a financial application might apply additional checks to detect potentially fraudulent transactions or prevent sensitive financial information from being exposed.

The gateway acts as a single, central moderation point instead of every agent implementing and maintaining its own security and safety checks

Some popular guardrail providers integrated with LiteLLM are Presidio (Microsoft), AWS Bedrock Guardrails, and Lakera AI.


## Prompt Caching
## Tool Gateway
