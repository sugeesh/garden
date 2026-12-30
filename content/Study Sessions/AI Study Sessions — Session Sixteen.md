Date - 29/12/2026

Session Fourteen ended on the idea that prompts steer a model and architecture protects it. This session was about one piece of that architecture: a gateway that every agent call has to pass through.

We looked at two open-source projects, agentgateway and Agent Router, both now part of the Agentic AI Foundation under the Linux Foundation. The demo used agentgateway, with three LangChain agents behind one address. We then compared it with how AWS does the same jobs.

## What we covered

### Agents talking to everything

Three agents that each use four services make twelve connections. Every one of them needs a key, a set of permissions and some kind of limit, and every agent ends up handling those on its own. Keys get copied around, any agent can reach any tool, and nobody has a full record of what was called.

> Every agent reinvents security, badly.

### What an AI gateway does

A gateway puts one front door between the agents and everything they use. At the door it asks the same questions of every call:

- **Who are you?** Identity.
- **Is it allowed?** Policy.
- **Is it safe?** Guardrails.
- **Too many calls?** Rate limits.
- **Write it down.** Logs.

Only then does it route the call to a tool, a model or another agent.

The pattern is not new. Sending all outgoing traffic through one controlled exit is usually called an egress gateway, or more generally a forward proxy, and companies have done it with web traffic for years. An AI gateway is that idea with an understanding of LLM and MCP traffic.

### The door works both ways

Going out, our agent calls models and tools, and the worry is that the agent gets tricked. Coming in, other people's agents and apps call our MCP servers, and the worry is a stranger, or a caller with too much access. The same gateway can stand in both places.

> Door out guards the world from our agent. Door in guards our tools from the world.

### Two projects, different centres of gravity

agentgateway started at Solo.io and leans towards agents calling tools, with MCP and agent-to-agent traffic built in. Its strengths are guardrails and rate limits written for MCP.

Agent Router was previously called Envoy AI Gateway. It was started by engineers at Bloomberg and Tetrate, and is built on Envoy. It leans towards LLM traffic across many providers, with failover and token quotas.

Both can control which tools a caller may use, so that is not a reason to choose one over the other. If most of the traffic is agents calling tools, start with agentgateway. If most of it is LLM calls across several providers and the platform already runs Envoy, start with Agent Router. They can also run side by side.

### Demo one: same address, different tools

The demo ran in Docker Compose. A support agent, a QA agent and a DevOps agent shared the same code and the same URL. Only the system prompt and the token differed.

The support agent was given DeepWiki tools and the QA agent was given Playwright browser tools. The gateway reads the role from the token and leaves out any tool that role may not use. Ask the QA agent a DeepWiki question and it says it cannot help, because as far as it knows the tool does not exist. A fake token gets a 401 and nothing else.

We had seen that 401 for real while preparing. MCP Inspector would not connect, and the errors it showed were about OAuth and client registration, which made it look like a configuration problem. It had simply arrived without a token. Adding the header fixed it, and swapping one agent's token for another's is a quick way to see the tool list change.

> Identity decides what each agent can even see.

### Demo two: guardrails and fair limits

The gateway inspects the arguments of a tool call before it leaves. A question beginning with "ignore previous instructions" is stopped at the door, and so is one containing something shaped like a GitHub token.

For these two we called the tool directly instead of asking an agent. A model may reword or drop the bad text before it calls the tool, and then there is nothing for the gateway to catch.

Limits are kept per agent, using the identity in the token. When the QA agent uses up its own allowance, the support agent carries on.

### Demo three: the same door for models

The agents' model calls can go through the gateway as well. Each agent uses its own token as the API key, and the real OpenAI key never leaves the gateway. Changing model means changing a name.

That name does not have to be a real model. Ours was called `helpdesk-brain`, and the gateway tried a local Ollama model first and `gpt-4o-mini` second. With Ollama not running, the answer came from OpenAI and the agent's code did not change.

The same place handles protection and cost. A prompt with a card number is rejected, an email address is masked, and each agent has its own token budget per minute.

> Keys, failover and budgets become configuration, not code in every agent.

### One way out

None of this counts if there is a second door. The gateway only protects anything when it is the agent's only way out.

On Kubernetes, that means a NetworkPolicy that denies all outgoing traffic, then allows the gateway and DNS, with a network plugin that actually enforces it. On AWS, it means a private subnet with no route to the internet, and a VPC endpoint to reach the gateway.

### When the agent gets tricked

Suppose the agent reads a poisoned file telling it to refund $5,000, and it believes it. The policy at the gateway only allows refunds under $100, so the call is stopped and the attempt is logged. This is Session Fourteen's conclusion put into practice.

> The agent can think bad thoughts. It just cannot act on them.

A fixed limit can be a rule in the gateway itself. When the decision needs data the gateway does not have, such as an account limit or who owns a ticket, the gateway can ask an external policy service such as Open Policy Agent. That adds a network hop to each call, and if the service is down, the safe default is to refuse.

### The same jobs on AWS

agentgateway is one receptionist who does every job. AWS has a front desk and a team of specialists. AgentCore Gateway reaches the tools and models and limits traffic. AgentCore Identity handles login, AgentCore Policy holds the rules, Bedrock Guardrails is the safety filter, and AgentCore Observability keeps the logs.

agentgateway suits a team that uses several clouds, wants open source, and can run and patch it. The AWS version suits a team that already lives in AWS, wants it managed, and accepts the lock-in.

### Does an MCP server always need a gateway?

No, but it always needs a guard. One server with internal users can check its own callers, which AgentCore Runtime does with JWT, OAuth or IAM. Several servers, outside partners or per-tool rules are the point where a gateway in front pays off.

Once there is a gateway, the server has to be locked so that only the gateway can reach it. Otherwise people can use its own address and skip every rule.


## Slides

[[Session 16 - Agents Need a Front Door.pdf]]
[[agentgateway-vs-aws-sketch.pdf]]

## Session

https://youtu.be/G1e2IoQn7-Y

