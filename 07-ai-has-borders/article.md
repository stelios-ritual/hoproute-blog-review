HopRoute / The route is part of the story

# Your AI request has a departure point.

The country your chat request leaves from should be a choice you can see. HopRoute puts that choice in the chat connection.

You land somewhere new. The phone changes time zones. Your work doesn't. You open an AI chat to finish a note you started before the flight.

The question is the same. The network around it isn't. A service can see where a request comes from; a provider account can say even more about who sent it.

AI is already shaped by geography. Providers publish country lists. Features and access can differ by region. That's part of the world the request travels through, even when all you wanted was help with a paragraph.

> If the route matters, I should be able to see the route.

## Pick the country for your chat connection.

HopRoute is an AI VPN. In its chat, you can choose the country of a regional gateway. Your supported request goes from that gateway through pooled provider access. The model reply comes back the same way.

The provider-facing connection uses the gateway's network origin and provider account, rather than your home IP, personal upstream login or direct provider billing card. That's the privacy point of the country switch: a legible origin for an AI connection that isn't your everyday provider identity.

<!-- figure:start -->
**Chat: choose the gateway country**

You / chat → HopRoute gateway + pooled provider account → Model processing

You / chat ← HopRoute ← Model answer

Selected country describes the gateway's onward connection. The model may process or store data elsewhere.
<!-- figure:end -->

A regular VPN can change an IP. Sign into your personal AI account afterward, and the provider still has that account. HopRoute uses shared provider access for the configured request too.

<!-- figure:start -->
**Same prompt. Different account at the door.**

- **Direct AI account:** Your network exit IP and personal provider account carry the request.
- **Network VPN + login:** A VPN can change the IP; your signed-in AI account still carries the request.
- **HopRoute:** A chosen chat gateway country and pooled provider account carry the onward request.

Prompt content still reaches the provider. Country choice changes the gateway origin, not its retention rules.
<!-- figure:end -->

This is a route choice, not a promise to bypass a provider's country rules. It doesn't change your legal eligibility, guarantee a model is available, or say where inference and data storage happen. Provider terms still matter. The benefit is knowing which gateway country makes the onward connection for chat.

## What about the calls your agent makes?

The country picker is for chat. Standard coding connectors select a gateway automatically. If you connect Claude Code through HopRoute, its configured model calls still use shared gateway and pooled provider access. It may send fresh code context and tool results on each turn while working on one task.

<!-- figure:start -->
**Agent: the network chooses the gateway**

1. **Model call** — Configured Claude Code sends task + selected context → HopRoute gateway/pool → model; the reply returns through HopRoute.
2. **Tool work** — Claude Code reads a file, changes code or runs a test in its workspace.
3. **Another model call** — Selected tool result + updated context → HopRoute gateway/pool → model; the reply returns. Repeat as needed.

Each configured model round trip passes through shared access; coding connectors select the gateway automatically.
<!-- figure:end -->

That distinction matters. Don't read the chat's chosen country as a fixed route for every coding call. The common protection is the shared upstream connection identity, not one global location setting.

## The route needs honest boundaries.

HopRoute cannot make words inside a prompt anonymous. If you include your name, a customer record or a revealing file path, the model receives it. A closed model provider's retention practices depend on that provider and its settings, not on a gateway country.

Protected executors use sealed provider credentials in TEEs; attestation can check the environment before a key is released. Ritual records execution commitments and settlement. These make credential handling and accounting more checkable. They don't turn a regional gateway into a data-residency guarantee.

<!-- figure:start -->
**Three jobs, three boundaries**

- **Shared gateway:** Upstream network origin and pooled provider access.
- **TEE executor:** Protected use of sealed provider credentials.
- **Ritual chain:** Checkable execution commitments and settlement records.

None of these layers establishes where a closed model runs or stores the prompt.
<!-- figure:end -->

The Shadownet beta uses test-network credit. Open the chat. Choose a gateway country. Ask a question worth answering. You should know where the connection starts, and which account carries it onward.

For the broader geography context: [OpenAI publishes supported-country rules](https://help.openai.com/en/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories) and [Google publishes Gemini web availability by country](https://support.google.com/gemini/answer/13575153). These lists are provider rules, not HopRoute access guarantees.

[Try the Shadownet beta](https://shadownet.hoproute.ai/app/)
