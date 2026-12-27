<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/maivn-logo_dark-bg.svg">
  <img src="assets/maivn-logo_light-bg.svg" alt="mAIvn" width="220">
</picture>

# You build the experience. We power what's beneath.

mAIvn is the production layer that runs AI agents in your product. Connect your tools, keep the fields you mark private out of model requests, and decide which actions need your approval.

[**Start building**](https://developer.maivn.io/signup) · [Documentation](https://developer.maivn.io/docs) · [Pricing](https://maivn.io/pricing) · [Trust](https://maivn.io/trust)

## Your first agent

```bash
pip install maivn
```

```python
import os

from maivn import Agent


def get_weather(city: str) -> dict:
    """Get the current weather for a city."""
    return {"city": city, "temp_f": 72, "conditions": "sunny"}


agent = Agent(
    name="Weather Assistant",
    api_key=os.environ["MAIVN_API_KEY"],
    system_prompt="Answer weather questions. Use your tools when they help.",
    tools=[get_weather],
)

print(agent.invoke("What's the weather in Austin?").response)
```

Your function stays in your process. The agent decides when to call it, and mAIvn runs the model and keeps the record. You need Python 3.11 or newer and a key from the [Developer Portal](https://developer.maivn.io/signup).

## Where to start

| If you want to | Go to |
| --- | --- |
| Build an agent in Python | [**maivn**](https://github.com/mAIvn-developer/maivn), the SDK |
| Learn from working examples | [**maivn-demos**](https://github.com/mAIvn-developer/maivn-demos), one folder per lesson |
| Run and inspect agents on your own computer | [**maivn-studio**](https://github.com/mAIvn-developer/maivn-studio) |
| Connect a service you already use | [**maivn-tools**](https://github.com/mAIvn-developer/maivn-tools), more than 170 toolsets |
| Read the code that encrypts private data on your side | [**maivn-private-data-vault**](https://github.com/mAIvn-developer/maivn-private-data-vault), in Rust |
| Add an agent to an Anvil app | [**maivn-anvil-connector**](https://github.com/mAIvn-developer/maivn-anvil-connector) |

## See a run

A customer's order arrived damaged. The agent checked the policy, asked a person, and created the replacement after the yes.

![mAIvn Studio showing a finished support run, approved by a human reviewer](assets/studio-run.jpg)

<sub>mAIvn Studio with sample orders in a local demo store. Nothing was shipped.</sub>

## Want us to build it with you?

With [mAIstros](https://maivn.io/maistros), our team designs and builds the agent, or the whole application, with you. Write to [hello@maivn.io](mailto:hello@maivn.io).

<sub>Available to businesses in the United States.</sub>
