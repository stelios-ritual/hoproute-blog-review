HopRoute · An AI VPN for the agent loop

# You typed one sentence. Your agent kept talking.

One instruction can send code, test output, and retries to a model again and again. The account behind that connection matters on every call.

You leave Claude Code with a task: find out why the export fails, fix it, and run the tests.

Simple enough. You go refill your coffee.

The agent reads a file. It asks the model what to try. It changes something, runs a test, and gets an error. Back goes the error, along with enough context to make sense of it. Another response. Another attempt.

You typed one sentence. A whole working conversation followed.

That conversation can contain proprietary code, a half-formed decision, an embarrassing workaround, the name of an unreleased feature. It's the texture of work in progress, sent out in small pieces while you get on with your day.

**Your agent needs context. That doesn't mean every model connection needs your personal provider identity along with it.**

## The connection matters on every call

HopRoute is a VPN built for AI requests. Supported model calls go through shared gateways and pooled provider access. The upstream connection uses the gateway's network origin and provider credentials, separating it from your home IP, personal provider account and that account's billing relationship.

**Every model call carries a connection identity.**

| At the upstream provider | Direct, with your own account | Claude Code configured through HopRoute |
|---|---|---|
| Connection | Your network's exit IP | A regional gateway IP |
| Account | Your personal provider login | Pooled provider access |
| Billing relationship | Your provider account's, if paid | No personal provider card attached to upstream access |

The code and tool output your agent sends still reach the model. Those contents can identify you or connect calls; provider retention policies still apply.

A regular VPN can change the network address a provider sees. Signing into your own provider account still supplies an account identity. HopRoute changes both parts of the connection: where the request comes from and whose provider credentials carry it.

In a chat, the round trip is easy to see. You ask, the gateway makes the onward request, and the model's answer comes back through HopRoute.

[Figure 1 — Chat round trip: Person and chat → request → HopRoute gateway → request → Model processing. Model processing → reply → HopRoute gateway → reply → Person and chat. Upstream calls use the gateway's network origin and pooled provider access. The provider still receives the content.]

With an agent, those round trips keep happening while you're doing something else. Configure Claude Code's model connection through HopRoute once, and each call uses that shared gateway and pool identity boundary. The first question. The retry with the stack trace. The next request carrying relevant test output.

[Figure 2 — The agent keeps working: You give Claude Code one task. (1) Configured Claude Code sends the task and selected context → HopRoute → Model. (2) The model's response or tool instruction returns → HopRoute → Claude Code. (3) Claude Code runs a local workspace tool. (4) Relevant tool output and context go → HopRoute → Model again. (5) The next response returns → HopRoute → Claude Code. Repeat local tool work, request, response. Each model call uses gateway origin and pooled provider access. Claude Code keeps working context under its own controls. Selected code and tool output sent for inference leave the workspace. Separate tool-service traffic isn't automatically routed through HopRoute.]

The connection covers those configured model calls. It doesn't tunnel your whole laptop. Chat lets you choose the gateway region that makes the onward request; stock coding connectors select their region automatically. Gateway location doesn't establish where the model runs or where its data resides.

## Separate the connection. Understand the boundary.

This is privacy through identity separation. You can use frontier models without supplying your personal upstream provider account and its billing details as the basis for access.

It isn't a promise that the content becomes anonymous. A customer name pasted into a prompt remains a customer name. HopRoute doesn't automatically scrub identifying details out of your code, messages or tool output. Content and metadata can still connect requests or reveal who you are.

The provider also still processes the content. Its retention rules depend on the provider and account configuration; HopRoute cannot guarantee that a closed model provider deletes what it receives. Provider-side retention options, where available, address a separate question from the identity of the connection.

That boundary is useful precisely because it's concrete. A request can arrive through pooled access instead of your personal login and home network. You still choose what information to put inside it.

## Protection underneath the connection

Shared provider keys need a protected place to be used. HopRoute seals supplier and provider credentials to registered executors in hardware-isolated environments called TEEs. Attestation can check the expected environment before a key is released.

The work and charges also need records people can check. Ritual coordinates capacity, execution and settlement. Commitments and accounting are harder to rewrite; the model-call path puts hashes and route or settlement metadata on chain, rather than raw prompt text.

These safeguards have specific jobs. Protecting provider keys doesn't put the model itself inside an encrypted enclave. Parts of the path can handle plaintext. A blockchain record doesn't prove an answer correct, control provider retention or make funding anonymous. You also trust HopRoute at the routing hop.

## Give it one real task

HopRoute supports chat and configured coding tools including Claude Code, Codex and OpenCode, with model families including Claude, GPT and Gemini.

The Shadownet beta runs on test-network credit. Try a small task you'd actually hand to an agent: explain a function, investigate a failing test, or work through a modest fix. Configure the model connection through HopRoute and let the back-and-forth happen.

Your agent keeps working. Its model calls go out through shared access, with some distance between the connection and your personal provider identity.

[Try the Shadownet beta](https://shadownet.hoproute.ai/app/)
