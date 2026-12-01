HopRoute / A different choice

# Privacy shouldn't cost you the model you need.

You can want a frontier model and still want distance between your questions and your personal provider account. Those are not opposing wishes.

The laptop fan starts up before the answer does. You watch a local model work through the first half of a messy question. It gives you something useful. Then it misses the part that mattered.

Maybe the local model is enough for the next task. Maybe your machine isn't. You shouldn't have to pretend either answer is universal.

This is the privacy tax people quietly pay with AI: settle for less help on a task that needs more, buy and manage more hardware, or send the question through a personal account you would rather keep out of it.

> I want the good model. I also want a little distance.

That isn't a strange request. It's the way people already think about a network connection. The missing piece is that AI apps often attach the question to your account even after a regular VPN changes your IP.

## Keep the model. Change the connection.

HopRoute is an AI VPN for supported Claude, GPT and Gemini model families. Your chat or configured coding tool sends a request through a shared gateway and pooled provider access. The upstream connection uses that gateway's network origin and provider account, rather than your home IP, personal provider login or direct provider billing card.

<!-- figure:start -->
**Three ways to ask**

- **On your device:** A local model can keep inference on your hardware. Quality and speed depend on the model and machine.
- **Direct provider account:** A hosted frontier model gets the prompt through your own provider login and connection.
- **Through HopRoute:** A supported hosted model gets the prompt through a shared gateway and pooled provider access.

Different privacy boundaries, different trade-offs.
<!-- figure:end -->

You still choose the model that fits the job. Local AI remains a good choice when keeping a task on your own machine matters most. HopRoute is for the moments when you want a supported frontier model without making your personal provider account the front door.

In chat, there's another familiar VPN control: choose the country your gateway connection comes from. It changes the origin of the onward request, not the model's physical location or data-storage country. Coding connectors choose a gateway automatically.

<!-- figure:start -->
**One prompt. One reply.**

You / chat → HopRoute gateway + pooled provider account → Model processing

You / chat ← HopRoute ← Model answer

The provider processes the content; the connection uses HopRoute's gateway origin and pooled account.
<!-- figure:end -->

## The same decision comes back in an agent loop.

A chat question is one round trip. A coding agent may make many. Ask Claude Code to fix a test, and it can send code context, get a response, run a local tool, then send the result back for another model call.

Configure its model connection through HopRoute and those supported model calls use shared gateway access each time. The tool still works in your workspace. The selected context it sends for inference still goes to the model.

<!-- figure:start -->
**One task. Several model calls.**

1. **Model call** — Configured Claude Code sends task + selected context → HopRoute gateway/pool → model; the reply returns through HopRoute.
2. **Tool work** — Claude Code reads a file, changes code or runs a test in its workspace.
3. **Another model call** — Selected tool result + updated context → HopRoute gateway/pool → model; the reply returns. Repeat as needed.

Only configured model calls are shown. Local tool work and other network services have their own paths.
<!-- figure:end -->

## Privacy has more than one dial.

HopRoute changes the upstream connection identity. It does not remove names or secrets you type into a prompt, and it cannot promise what a closed model provider retains. Provider settings and policies govern that part. A local model can keep the entire inference task on your own hardware; that's a different boundary.

Under the shared connection, sealed provider credentials are used in protected executors called TEEs. Attestation can check the expected environment before a key is released. Ritual makes execution commitments and settlement records checkable. Those are useful safeguards for the handoff and accounting; they do not put a closed frontier model inside HopRoute's protected hardware.

<!-- figure:start -->
**What each layer actually does**

- **Shared gateway:** Upstream network origin and pooled provider access.
- **TEE executor:** Protected use of sealed provider credentials.
- **Ritual chain:** Checkable execution commitments and settlement records.

A TEE does not establish confidential inference at a closed provider; chain records do not establish provider deletion.
<!-- figure:end -->

There is no need to turn privacy into a purity test. Choose local when local is right. Choose a frontier model when you need one. Know which identity is attached to the connection when you do.

The Shadownet beta uses test-network credit. Try one real task, with credentials and unnecessary personal details left out.

[Try the Shadownet beta](https://shadownet.hoproute.ai/app/)
