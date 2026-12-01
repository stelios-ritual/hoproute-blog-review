Introducing HopRoute · An AI VPN

# The second before you hit Enter

You paste a contract clause, a salary email, or a failing function. Then you pause. That unfinished work doesn't need your personal AI-provider account attached.

The document is open. You have a question ready. The draft itself isn't ready for anyone else.

Let's say it's the function. You're six lines into a debugging prompt when your finger hovers over Enter.

You've pasted the failing function. Under it, you've added what you expected to happen, what actually happened, and a slightly irritated note about a workaround you don't trust. You delete the note. Put part of it back. Replace a colleague's name with ‘someone on the team.’

The cursor blinks.

The question is useful now. It's also a small window into work that isn't ready for an audience: an uncertain fix, a deadline, the part of the system you don't quite understand yet.

You want an answer. You're less sure about tying the question to your everyday account.

That's a reasonable hesitation.

A lot of what we bring to AI is ordinary, private work. We try out a sentence before we say it. We ask the basic question we'd rather not interrupt somebody with. The prompt gets useful precisely because we let some unfinished thinking show.

Taking a name out of the prompt helps with what you're telling the model. It doesn't change the provider account you're signed into, its billing relationship or the IP address your connection uses. Those are separate pieces of identity, and they deserve attention too.

## A different identity at the other end

That's why we're introducing **HopRoute, an AI VPN**.

HopRoute connects you to supported models in the Claude, GPT and Gemini families through shared gateways and pooled upstream accounts. The model provider sees the gateway IP and pooled account, rather than your home IP, personal provider account or billing card.

A network VPN can change the IP address a service sees. Signing into your personal provider account still identifies that account. HopRoute carries the separation through to the upstream account and payment relationship.

<!-- identity-compare:start -->
**Your question. A different account at the door.**

| At the upstream provider | Direct, with your own account | Through HopRoute |
|---|---|---|
| Connection | Your network's exit IP | A regional gateway IP |
| Account | Your personal provider login | Pooled provider access |
| Billing relationship | Your provider account's, if paid | No personal provider card attached to upstream access |

The upstream account and network origin change. Submitted content can still identify you, and provider retention rules still apply.
<!-- identity-compare:end -->

## Choose where your chat connection leaves from

In chat, you can choose the gateway's country. That's where the onward connection starts; it doesn't establish where the model runs or where its data resides. This connection carries supported AI requests, rather than all the traffic from your device.

> The unfinished version of your work deserves a boundary, too.

<!-- chat-flow:start -->
### One message. One reply.

*You ask: “Why is this function failing?”*

```text
REQUEST
Your chat → HopRoute gateway + pooled account → Model provider

RESPONSE
Your chat ← HopRoute gateway + pooled account ← Model provider

Provider-facing identity: gateway IP + pooled upstream account.
Your home IP, personal provider account and billing card
are not the identity used for this upstream connection.
```

Conceptual chat flow. The request passes through HopRoute's gateway and pooled account to the model provider; the response returns through HopRoute. The selected country is the gateway location, not a guarantee about inference location or data residency.
<!-- chat-flow:end -->

The model provider still processes what you submit. Names or other identifying details you put in a prompt aren't automatically scrubbed. HopRoute doesn't guarantee what a closed-source provider retains; retention controls depend on what that provider supports and the conditions attached.

## Take that choice into your tools

The debugging question rarely ends in the chat window. An explanation turns into an edit. You want to try the fix where the code lives, or come back to chat to untangle the next decision.

HopRoute lets you keep the **same connection** as you move between web chat and supported coding integrations, including Claude Code, Codex and OpenCode. Coding connectors may select a gateway automatically.

Set Claude Code to use HopRoute, then give it the task. It can make several model calls while it works, sending context and tool results through the configured connection.

<!-- agent-flow:start -->
### You ask once. The agent keeps working.

*Your instruction to Claude Code: “Fix the failing test.”*

```text
MODEL CALL 01
Claude Code → task + code context → HopRoute gateway/pool → Model
Claude Code ← next step / tool request ← HopRoute gateway/pool ← Model

IN YOUR WORKSPACE
Claude Code reads a file, edits code, or runs a test.

MODEL CALL 02
Claude Code → tool result + task context → HopRoute gateway/pool → Model
Claude Code ← next step / answer ← HopRoute gateway/pool ← Model

REPEAT AS NEEDED THROUGH THE CONFIGURED CONNECTION
Provider-facing identity: gateway IP + pooled upstream account.
Supported coding connectors may select the gateway automatically.
```

Conceptual model-call loop with Claude Code configured to use HopRoute. The provider sees the gateway and pooled account on each model call. Code excerpts and tool results included in requests still reach the provider. Claude Code manages its own working context; separate tool-service traffic is outside this diagram.
<!-- agent-flow:end -->

The connection also comes with a shared prepaid usage balance. Spending follows usage, with no required HopRoute subscription. Shadownet is a test-network beta; the beta uses test credit.

## What backs the connection

The gateway and pooled account separate your personal upstream identity from the request. Other safeguards have narrower jobs.

Provider keys need a protected place to be used. HopRoute handles sealed credentials in a trusted execution environment, or TEE; attestation can check that protected environment. Usage also needs a record people can check. Ritual supplies execution commitments and settlement records.

Those protections support the connection and the integrity of its accounting. They don't prove how a model provider handles your prompt content.

<!-- trust-layers:start -->
### Three jobs. Clear boundaries.

| Layer | What it protects |
|---|---|
| Shared gateway + pool | The provider-facing connection uses a gateway IP and pooled account. |
| TEE executor | Protected handling of sealed provider credentials. |
| Ritual blockchain | Checkable commitments and settlement records. |

These layers protect the upstream identity, provider credentials and integrity of settlement records. They do not establish what a closed-source model provider retains.
<!-- trust-layers:end -->

## Try it on something unfinished

Bring one real task to HopRoute. The bug you've already spent too long trying to describe is a good place to start. Leave credentials and unnecessary identifying details out, and give the model the context it needs to help.

You don't have to make the prompt look finished before you ask for help. That was the reason for opening the window in the first place.

[Try the Shadownet beta](https://shadownet.hoproute.ai/app/)
