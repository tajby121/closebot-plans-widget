# CloseBot website chatbot: what the free plan includes, what the widget can actually do, and when paying is worth it (settings walkthrough + plan table)

CloseBot's website chatbot is a chat widget that greets a visitor, qualifies them, handles objections and puts a meeting on your calendar without you touching it. You can have one live on your site for $0 with no credit card, and the signup builds your first agent from your website or business name in about two minutes. The free plan is a working agent with real limits, and the most visible one is the "Powered by CloseBot" badge under the chat header that only a paid plan can turn off.

Below: the plans and the prices CloseBot's documentation lists, the widget settings that actually change how the chat looks and behaves, where the widget stops and your CRM starts, and the cases where a $0 chat plugin is the better buy.

> **Most readers should start free and stay there until the badge bothers them.** It costs nothing, it books appointments, and it shows you whether the agent handles your traffic before you take on a monthly bill. Paid Business plans start at $64/month; the Agency plan for reselling to clients is $397/month. 👉 [Start a free CloseBot agent from your website](https://app.closebot.com/register?fpr=li87)

## CloseBot plans and prices

CloseBot's homepage points you to a *plans* link in the header rather than printing prices inline. The figures below come from CloseBot's own plan documentation, which splits accounts into Free, Business and Agency. Check the plans page at checkout anyway; documentation and live pricing can drift apart.

| Plan | What you get | Price | Billing | Sign up |
| --- | --- | --- | --- | --- |
| **Free** | 1 user seat; job flows capped at 5 actions; 2 of the 5 AI providers; 100 messages/month included; 1MB knowledge storage; "Powered by CloseBot" always visible; no live chat support | $0 | Monthly; $0.08 per message after the 100 included | [Create a free account](https://app.closebot.com/register?fpr=li87) |
| **Business — 1 job flow** | Every free-plan lock removed; 500-message ceiling; 1 seat included | $64/mo | Monthly, cancel anytime | [Get this plan](https://app.closebot.com/a?fpr=li87) |
| **Business — 3 job flows** | Same as above, three job flows | $197/mo | Monthly, cancel anytime | [Get this plan](https://app.closebot.com/a?fpr=li87) |
| **Business — 10 job flows** | Same as above, ten job flows | $297/mo | Monthly, cancel anytime | [Get this plan](https://app.closebot.com/a?fpr=li87) |
| **Business — unlimited job flows** | Same as above, no cap on job flows | $397/mo | Monthly, cancel anytime | [Get this plan](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Unlimited agents across unlimited sources; re-bill usage to your clients at your own markup; $0.006 per message | $397/mo | Monthly, cancel anytime | [Get this plan](https://app.closebot.com/a?fpr=li87) |

Job flows are the build units CloseBot counts on paid plans. The free tier caps any single flow at five actions and withholds some of the more advanced actions, which is the limit you'll hit first if you're building anything beyond a straightforward qualify-and-book script.

## What the monthly price doesn't cover

The base fee is only part of the bill. Three costs sit on top of it.

**Messages.** The free plan includes 100 messages a month, then $0.08 each. Business plans include a 500-message ceiling that you can raise month by month, and going over bills at 2x the normal rate from your wallet balance. Agency accounts pay $0.006 per message flat.

**Your AI provider tokens.** CloseBot V2 requires your own OpenAI or Anthropic API keys, and CloseBot doesn't cover the token costs those providers charge you. If you're budgeting, price this in separately rather than assuming the subscription is the whole number.

**Seats and storage.** Extra users are $5/month each on Business and Agency. Knowledge storage includes 1MB; add-ons run $0.10 to $3.00 per MB per month on Business depending on volume, or $0.006 per MB per day on Agency. The free plan is capped at 1MB with no upgrade path.

CloseBot's own comparison table labels its pricing "Fixed" and the pricing of HighLevel, HubSpot, SalesApe, BotPress and Appointwise "Variable." The base fee is fixed. The total isn't, because messages, seats, storage and tokens all move with usage. That's not a knock on the product, just the number you should actually plan around.

## What you can configure on the widget itself

The settings live under Sources → Chat Widgets → New Widget, with a live preview on the right that updates as you type. Nothing reaches your site until you save.

**Identity and copy.** *Widget Name* is internal only: it appears in your widget list and as the channel name on conversations, and visitors never see it. It's required, so you can't save without it. *Header Title* is what visitors see at the top of the open chat, and it defaults to "Chat" if you leave it blank. *Welcome Message* is the first line a visitor reads, and it doubles as the text that appears beside the bubble when an auto pop-up fires; leave it empty and pop-ups show only the icon. *Message Placeholder* is the hint inside the input box, defaulting to "Type a message…" and worth changing to something like "Ask about our pricing…" if you want to steer the first question.

**Appearance.** Primary Color drives the bubble, the header and the visitor's own messages. Theme offers Light, Dark or Detect system settings, which follows each visitor's device. For anything these don't cover, CloseBot supports custom CSS on embedded widgets. The bubble icon is one of four: Chat, Help, Smile or Headset.

**The four toggles, which matter more than the colours.**

- *Powered by CloseBot* — paid plans can hide it; the free plan always shows it.
- *Show Online Status* — a green dot on the bubble and in the header. Since the bot answers around the clock, the dot shows whenever the toggle is on.
- *Message Notification Sound* — a short ding on new bot messages and pop-ups. Browsers only play it after the visitor has clicked or typed somewhere on the page, so don't count on it for first contact.
- *Show Logs to Lead* — off by default, and it exposes the bot's reasoning, the tools it called and the knowledge sources it cited. CloseBot's docs suggest it for support bots and demos, and recommend leaving it off for sales chats where you don't want visitors reading the bot's reasoning.

Two more tabs handle the rest: Form collects name, email or phone before or during the chat, Target picks which pages show the widget, and Behavior controls when the chat pops open on its own.

## Website chat is one channel, and your CRM owns the others

The widget is an entry point, not the whole product. CloseBot answers across SMS, live chat, Facebook Messenger, Instagram DMs, WhatsApp and email, but which of those you actually get depends on what your connected CRM supports, and provider availability and charges apply on top.

The important mechanic: CloseBot doesn't re-authorise channels itself. It runs on the connections your CRM already owns, so there's nothing to reconnect per channel when you add one. That's convenient if you're on HighLevel or HubSpot, and it's the constraint to check first if WhatsApp or Instagram DMs are the reason you're shopping. Ask whether those are already live in your CRM before you assume the chatbot covers them.

No CRM isn't a blocker. CloseBot integrates natively with HighLevel, HubSpot and its own built-in CRM, and it also runs standalone. The company is HIPAA compliant and pitches itself at regulated industries such as healthcare and dental, with conversations staying inside your CRM's existing channels.

## Launch takes three steps, then you test and take over

1. Register. The two-minute signup builds your first agent from your website or business name.
2. Choose your integration type and the channels you want the agent booking on.
3. Click Publish to turn the free agent on.

Before publishing, you can run test conversations in a testing portal and roll back changes you don't like. After launch, any conversation can be paused for a human takeover, so a live chat with a real buyer doesn't have to stay with the bot. When a lead asks something the agent can't answer, Smart FAQ flags the question; you answer it once and CloseBot follows up with every lead who asked it.

Everything the UI does is also available through the API and a remote MCP server at api.closebot.com/mcp, so an AI assistant can read and operate bots, job flows, leads and sources. That's optional. Nothing about getting a widget onto a page requires a developer.

## Who this fits, and who should skip it

CloseBot suits agencies running agents for multiple clients, since the Agency plan is built around re-billing usage at your own markup. It suits businesses that lose leads to slow first replies and want a 24/7 responder that books rather than just collects an email. It suits regulated industries that need HIPAA compliance and want conversations to stay in the CRM.

Skip it if you want a static FAQ plugin that answers the same ten questions and nothing else; the qualification and booking machinery is the product, and you'd be paying for logic you won't build. Skip it too if you're not willing to have conversations live inside a CRM, or if your budget can't absorb per-message fees and your own AI token costs on top of the subscription.

## FAQ

**Can I use the free plan indefinitely?** Yes. It has no card requirement and no lock-in, and it books appointments. The limits are five actions per job flow, two of five AI providers, 100 messages a month, 1MB of knowledge, one seat, no live chat support, and the badge.

**How do I remove "Powered by CloseBot"?** Upgrade to any paid plan and turn the toggle off. There's no other route.

**Do I need a developer?** No. The builder is drag-and-drop and the widget is configured through forms. The API and MCP server exist for teams that want them.

**Can I run the website chatbot without a CRM?** Yes. Standalone mode works with no CRM attached, and you can also point it at CloseBot's own CRM.

**What languages does it handle?** 40 and counting, with CloseBot noting that if Claude and ChatGPT work in your language, the agent will too, since it runs on the same underlying models.

**How big is the install base?** CloseBot's site claims 1.4M+ booked appointments, 150k+ daily messages and 99.99% uptime, with a public status page backing the uptime figure. Those are the company's own numbers.

## Picking a plan without overbuying

Match the plan to how many separate agent builds you need, not to how big the business feels.

- One site, one offer, one booking flow → free until the badge or the five-action cap gets in the way, then Business at $64.
- Two or three distinct flows, such as sales and support or two service lines → the $197 tier.
- An agency building for clients and marking up usage → Agency at $397, where the re-billing margin is the reason to be on it.

Two things to confirm before you pay: whether the CRM channels you care about are already connected, and whether your monthly message volume will push past the included ceiling, since overages bill at double. If both answers are comfortable, the free plan is a low-risk way to find out how the agent handles your actual visitors.

👉 [Publish a free CloseBot widget and see what it books](https://app.closebot.com/register?fpr=li87)
