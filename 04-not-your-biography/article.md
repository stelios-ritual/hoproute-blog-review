HopRoute · An AI VPN for questions in progress

# A question is not a confession.

Half of what you ask AI isn't what you believe. Sometimes you're just thinking out loud. You can explore a messy thought without putting it under your everyday provider account.

You type a question about leaving your job. Then change it. You’re not ready to leave. You’re trying to work out why you keep thinking about it.

Maybe the question is about a message you haven’t sent. Or an idea you want to argue with before deciding whether you believe it. An AI conversation gives you somewhere to put the messy first version.

A search box might get a few keywords. An AI chat gets the unsent message, the reasons you keep rewriting it, and the question you still don't know how to ask.

That can be useful. People rarely arrive at a good decision fully assembled.

But consider what comes with the question when you use your own provider account. There’s the account itself. There may be a payment relationship, and the network connection you’re using. An intimate conversation arrives with a ready-made connection to your everyday identity.

Temporary Chat can keep a conversation out of your sidebar. [OpenAI says](https://help.openai.com/en/articles/8914046-temporary-chat-in-chatgpt) it won't use a chat to improve models while it stays temporary, though it may keep a copy for up to 30 days. Useful control. Different job. You're still using your provider account.

> The question is personal enough. You can put some distance between it and your provider account.

If those exchanges are kept, then exposed or combined with other information, unfinished thoughts can become a very confident story about you. A draft resignation looks like a plan. An argument you were testing looks like a belief. The identity attached to the material makes that story easier to aim at a person.

## Put a shared connection in between.

HopRoute is a VPN made for AI requests. It routes supported conversations through shared regional gateways and provider accounts. Your home IP, personal provider account and billing card are not supplied as the upstream connection identity. The provider receives the connection from the gateway.

**Same question. Different connection.**

| At the upstream provider | Direct, with your own account | Through HopRoute |
|---|---|---|
| Connection | Your network's exit IP | A regional gateway IP |
| Account | Your personal provider login | Pooled provider access |
| Billing relationship | Your provider account's, if paid | No personal provider card attached to upstream access |

The upstream account and network origin change. Words you submit can still identify you, and provider retention policies still apply.

An ordinary VPN can change the IP a service sees. If you then sign into your personal AI account, that account still identifies the session. HopRoute works at the AI app and API layer, using shared access in place of your personal provider account for configured requests.

**Your chat, out and back**

```text
You / chat ── prompt ──> HopRoute ── prompt ──> Model processing
You / chat <── reply ─── HopRoute <── reply ─── Model processing
```

Upstream identity: shared gateway + provider account. Your home IP, personal account and billing card are not supplied as that connection identity.

The arrows show requests and replies. Prompt content is sent for processing.

It’s a practical separation between getting an answer and bringing your own provider account into the exchange. You can ask for help through a shared connection, without opening a personal account with every model provider you use through HopRoute.

In chat, you can choose a gateway region: where the connection to the provider comes from. That gives the familiar VPN interaction a concrete job. It identifies the gateway’s origin, not where the model runs or where its data resides. Standard coding connectors use automatic gateway selection.

## The conversation includes the calls you don’t type.

This matters in coding tools too. You give an agent a task once, but it may call a model repeatedly as it reads files, runs a tool, and works out the next step.

With Claude Code configured to use HopRoute, each model call in that configured path goes through the shared connection, including calls carrying tool results and fresh context. The response returns through HopRoute. The account separation follows the model calls as the task develops.

**One task. Repeated model calls.**

```text
You give the task once
          ↓
Configured Claude Code ── task / context ──> HopRoute ──> Model
Configured Claude Code <── next step / reply ─ HopRoute <── Model
          ↓ run local/workspace tool
          ↑ receive tool result
Configured Claude Code ── result / new context ─> HopRoute ─> Model
Configured Claude Code <── next step / reply ───── HopRoute <─ Model
          ↻ Repeat as needed
```

Every configured model call uses shared gateway access and provider credentials.

Claude Code runs tools locally and keeps context under its own controls. Submitted tool/file context can leave the workspace; other tool-service traffic is outside this model-call diagram.

## Protect the handoff. Make the terms checkable.

Someone has to account for the work done through a shared connection. Ritual records execution commitments and settlement, so those records can be checked and are harder to rewrite. This model-call path puts hashes, commitments and accounting metadata on chain rather than raw prompt text.

The shared provider keys also need protecting. They are sealed to registered executors in hardware-isolated environments called TEEs. Attestation can check the expected environment before a key is released. That limits where those delegated keys can be used.

These layers support the shared connection in different ways. The gateway provides upstream access, the protected executor handles delegated credentials, and the chain makes settlement records checkable. You can understand the job of each part without treating a privacy label as an explanation.

**Different layers, different jobs**

| Layer | What it protects |
|---|---|
| Routing | Gateway origin for AI requests |
| Gateway | Separation from your personal upstream account |
| TEE | Delegated provider credentials |
| Ritual | Execution records and settlement integrity |

Each layer has a specific role in the shared connection.

The boundary is straightforward: the provider processes your prompt as supplied, including identifying details you include. HopRoute does not guarantee a closed-source provider’s retention practices. Other parts of the path can handle plaintext, and metadata can be correlated. A TEE protecting credentials doesn’t hide the frontier model’s processing; chain records don’t encrypt prompts or prove answers true.

You can use Claude, GPT and Gemini model families in supported chat and configured coding workflows, including Claude Code, Codex and OpenCode. The same idea carries across them: useful AI access through a shared connection instead of your personal upstream account.

Try a question you want help thinking through. The Shadownet beta uses test-network credit.

You’re allowed to be undecided. You can choose how your question reaches a model while you’re still figuring out what you think.

[Try the Shadownet beta](https://shadownet.hoproute.ai/app/)
