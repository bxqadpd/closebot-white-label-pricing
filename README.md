# White Label AI Agent Platform: What CloseBot Costs, Which Plan Unlocks the White Label, and How the Per-Message Math Works (Full Plan Table)

CloseBot sells its white label on the Agency plan at **$397 per month**, with a **$0.012 platform fee on every message** you're allowed to re-bill to your own clients. The $64 business tier runs agents for your own company, and the free plan is a 100-reply test drive. The gap between those tiers is the whole decision, so here is every plan CloseBot publishes, what the white label actually includes, and the two cost lines that decide whether reselling makes you money or just keeps you busy.

> **Quick pick:** running agents for your own business, buy Business at $64/mo. Selling done-for-you agents under your own brand, you need Agency at $397/mo, the only tier with the re-billing and white-label portal. Testing the builder, stay on Free.
> 👉 [See CloseBot's plans and current prices](https://closebot.com/plans?fpr=li87)

## All CloseBot plans side by side

| Plan | Who it fits | Replies and usage | Price and billing | Get started |
| --- | --- | --- | --- | --- |
| **Free** | One-person businesses testing the builder; unlimited agents, 1 seat | 100 AI replies/month, then $0.08 per extra message | $0, no commitment | [Start on the Free plan](https://closebot.com/plans?fpr=li87) |
| **Business** | Your own company's lead qualification and booking | Up to 100k AI replies; no per-message fee inside the limit, wallet overage beyond it | $64/mo, month to month | [Open the Business plan](https://closebot.com/plans?fpr=li87) |
| **Agency** | Reselling: white-label client portal, re-billing at your own markup | Unlimited agents and sources; $0.012 per message, re-billable | $397/mo, 7-day trial | [Start the 7-day Agency trial](https://closebot.com/plans?fpr=li87) |
| **Growth** | Custom requirements: HIPAA support, SLAs, quarterly audits, priority uptime | Custom | Quoted on request | [Ask about Growth pricing](https://closebot.com/plans?fpr=li87) |

Two naming notes so you don't get lost in the checkout flow. The $64 tier appears as Business in CloseBot's own help documentation and as Core in some reviews, and it's the same plan. Business also carries unlimited team seats and unlimited training uploads, which matters if you're handing agents to a few account managers.

## Where the white label actually starts on CloseBot

CloseBot's plans-page FAQ says the business plan doesn't give you the view for setting up re-billing and white labeling, and that the agency plan does, including during its 7-day trial. So the white label isn't an add-on you can bolt onto the cheap tier. It's the reason the Agency plan exists, and it costs $397/month against $64. That's **$4,764 in subscription fees in year one** before a single client message.

One caution before you pay. At least one recent third-party plan breakdown lists the white-label client portal as part of the $64 tier, which contradicts CloseBot's own page. If white label at $64 is the thing that decides your purchase, get it confirmed in writing first. Everything else on this page follows CloseBot's published plans.

That price point tells you who CloseBot is built for. This is not a tool for someone who wants to resell at $49/month and keep the difference. At $397/month you need roughly four clients paying $100/month just to cover the subscription, and that's before message fees and your own AI provider costs.

## The industry norm: white label is a mid-tier feature

If you're comparing platforms, budget for the white-label jump rather than the advertised entry price. Stammer, one of the more transparent competitors on this point, prices its Standard plan at $49/month and states plainly that white labeling isn't included, then charges $99/month for Pro White Label. That's **$600 a year** to remove the vendor's branding at monthly billing.

CloseBot's version of the same jump is $333/month, or about $4,000 a year. Both platforms are selling the same thing at that tier: your logo, your domain, and a portal your client logs into without seeing the vendor's name. The difference is scale. Stammer's $99 tier includes 5+ chat agents and 5+ voice agents, extra agents at $10/month each, and a 14-day trial. CloseBot's $397 tier assumes you're running a service business with real clients, not testing an idea.

## Four cost lines, not one subscription

CloseBot's pricing has more moving parts than the plan table suggests. Here's what actually lands on your statement.

**1. The subscription.** $0, $64, or $397 per month, billed month to month. No annual discount is published on the plans page.

**2. The per-message platform fee.** On Agency accounts it's $0.012 per message, and you re-bill it at whatever markup you set. On Free it's $0.08 for every message past the 100 included. On Business there's no per-message charge inside your limit; past the limit you can switch on wallet-based overage protection.

There's a discrepancy worth knowing about. CloseBot's help-center article on the Free, Business and Agency plans lists **$0.006** per message for agency accounts, while the plans page and a November 2026 review both say **$0.012**. The plans page is the newer official source, so treat $0.012 as current, but confirm the rate inside your portal before you build client pricing on it. Doubling that number halves your margin.

**3. Your own AI provider tokens.** CloseBot V2 requires you to use your own OpenAI or Anthropic API keys, and the per-message fee doesn't cover any of those token costs. This is the line most plan comparisons skip, and it's the one that scales with your clients' chatter.

**4. Knowledge library storage.** CloseBot bills on the actual text size of what you upload, not the file size, so a video costs only its transcript. For scale: 1MB of text is roughly 1,000 pages.

The wallet mechanics are the part reviewers complain about. Each client has a wallet they top up, and those payments go straight to you through your own Stripe account. You have a separate wallet that pays CloseBot. The markup you configure is your profit, and the client's balance is what keeps their agent answering. On G2, where CloseBot sits at 4.8/5 across 197 reviews, the recurring criticism isn't the AI quality, it's the prepaid wallet dashboard: reviewers say it takes digging to see what's consuming credits and when the balance is running low, and that clearer low-balance warnings would help. Auto-reload fixes most of it once you set it up.

👉 [Check the Agency plan and its 7-day trial](https://closebot.com/plans?fpr=li87)

## The API key rule that sets your floor price

Because you bring your own keys, your true cost per reply is the $0.012 platform fee plus whatever your chosen model charges for that exchange. CloseBot doesn't absorb the second part. Your floor price is therefore a number you control through model choice, which is the same lever Stammer gives Pro subscribers (attach your own OpenAI or Anthropic keys and skip chat usage costs) and the only option OpenLivery offers, since it requires a bring-your-own OpenRouter key.

Run the arithmetic on the platform fee alone and it stays modest at small volume. At 5,000 messages a month you're paying $60 in fees against a $397 subscription. At 40,000 messages the fee reaches $480, which is more than the subscription itself. That crossover point is where your markup discipline starts to matter more than which plan you picked.

## Channels: what CloseBot documents and what it doesn't

CloseBot's published material describes agents that hold conversations, qualify leads, book appointments, tag contacts, map custom fields, trigger CRM automations and send follow-ups. The documented integrations are HighLevel and LeadConnector, HubSpot, and Stripe for the agency wallets. If your clients live in HighLevel, that native connection is the main reason to pick CloseBot over a general-purpose builder.

What the plan pages don't publish is a channel matrix. There's no voice agent in the documented feature set, and WhatsApp, Instagram DMs and SMS routing aren't spelled out. If a prospect needs phone calls or an official WhatsApp Business number, get written confirmation from CloseBot before you sell it. Here's how the platforms that do publish channel lists compare:

| Platform | Phone calls | WhatsApp official API | Instagram / Messenger | SMS | Web chat |
| --- | --- | --- | --- | --- | --- |
| Stammer | Yes, voice agents | Yes | Yes, both | Yes | Yes |
| Lety | Not listed | Yes, plus QR connection | Yes, DMs and comments | Yes, via Twilio | Yes |
| Customer2.AI | Yes | Not listed | Not listed | Yes | Yes |
| OpenLivery | Yes, via ElevenLabs on Twilio or Telnyx | Yes, plus QR | Planned | Not listed | Yes, embeddable widget |
| Agenthost | Not listed | Not listed | Not listed | Not listed | Yes, plus email and Telegram |

"Not listed" means the vendor's own materials don't claim it, not that it's impossible. Verify before quoting a client.

## Is a self-hosted white label AI agent platform cheaper?

OpenLivery is MIT-licensed and self-hosted, one installation per agency, with per-client portals that can run on the client's own domain. It records the real cost of every reply because you supply the OpenRouter key. The software costs nothing.

The bill doesn't disappear, it moves. You pay for the server, OpenRouter tokens, ElevenLabs for voice minutes, Twilio or Telnyx for phone numbers, Meta's WhatsApp fees, and someone's time for Docker, PostgreSQL, backups and upgrades. For an agency with a technical partner, that's a reasonable trade. For anyone who wants to sell an agent next week, the setup work is the expensive part, and there's no support line when a client's WhatsApp session drops.

## Who should skip CloseBot

**You need voice agents.** Nothing in CloseBot's plan documentation describes phone agents. Stammer, Customer2.AI and OpenLivery all do.

**You're not on HighLevel or HubSpot.** The native CRM connection is CloseBot's edge. Lety bundles its own agentic CRM with pipelines and deal stages, which fits better if your clients have no CRM at all.

**You're a solo operator chasing your first client.** $397/month is a real commitment before revenue. Stammer's Pro White Label at $99/month with a 14-day trial is the verified cheaper entry into white-label resale, and its $49 Standard tier is fine if you only need chat and voice basics for your own business.

**You need HIPAA or contractual SLAs.** That's the Growth tier, quoted on request.

## Questions buyers actually ask

**Does white label cost extra on CloseBot?** It's bundled into the Agency plan rather than sold as an add-on, so the cost is the $333/month jump from Business.

**How much can I charge my clients?** CloseBot says some agencies charge as little as $100/month while others make $10,000+ monthly from a single client. You set the markup in the portal and the client's wallet pays your Stripe account directly.

**What happens when a client's replies run out?** On Business you can enable wallet-based overage protection. On Agency, usage runs through the client wallet at your marked-up rate.

**Is there annual billing or a discount?** The published plans are month to month, and no annual discount appears on the plans page.

**How long is the trial, and can I get a refund?** The agency plan trial runs 7 days. No refund window is stated on the plans page, so use the trial to test the wallet and re-billing flow before you commit a card.

**Do I have to bring my own API keys?** Yes. CloseBot V2 requires your own OpenAI or Anthropic keys, and provider token costs are yours.

## Which plan to buy

Running agents for your own company, take Business at $64/month and skip the white label entirely. Selling agents to clients and already have two or three lined up, Agency at $397/month is the only tier that lets you put your brand on the portal and re-bill usage, and the 7-day trial is long enough to walk one client through the wallet flow.

Two things to confirm before you pay. Ask CloseBot to state your per-message agency rate in writing, since the help center and the plans page disagree between $0.006 and $0.012. And if you were planning to get white label at $64 based on a comparison table you read elsewhere, get that confirmed too, because CloseBot's own FAQ says otherwise.

👉 [Open CloseBot's pricing page and pick your plan](https://closebot.com/plans?fpr=li87)
