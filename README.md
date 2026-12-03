# AI Lead Qualification Software: What It Costs per Lead vs per Message, Which Plan Fits Your Volume, and When a Form Is Still Enough

AI lead qualification software is billed either per lead it qualifies or per message the agent sends, and that choice moves your monthly bill further than any feature comparison. QuickOn, the only tool here that publishes a complete per-lead price grid, charges $49 a month for 1,000 leads, about $0.049 each, down to $499 for 25,000 at roughly $0.02. CloseBot bills messages: $0.08 each past the 100 included on its Free plan, or a flat $0.012 per message on Agency plans that you re-bill to clients. A twelve-message qualification conversation costs $0.96 on Free-plan overage and $0.14 on an Agency plan.

Both models make sense. Which one is cheaper depends on how long your conversations run and how many of them you have, and that calculation is what most comparison pages skip. Below: what these tools automate, the three plans CloseBot sells, the arithmetic at 1,000, 5,000 and 25,000 leads a month, two questions that sort a real qualification system from a scoring widget, and the cases where a form and a routing rule still win.

> **Short version.** Leads arrive in chat, the goal is a booked appointment, and you run a few hundred conversations a month: start on CloseBot's Free plan, which costs $0 and includes 100 messages, then move to Business once your volume makes the included allowance cheaper than $0.08 a message. Agency reselling done-for-you agents: the Agency plan at $0.012 per message, with white-labeling, client wallets and a 7-day trial. 👉 [See CloseBot's plans and message allowances](https://closebot.com/plans?fpr=li87)

## What AI lead qualification software does that lead scoring doesn't

Traditional lead scoring assigns points for a job title or an ebook download when the lead arrives, and the number mostly sits there until someone edits the rules. AI qualification pulls behavioural, firmographic, intent and engagement signals into the score and updates it as they change, so three visits to your pricing page plus a new sales leader on the account can move a lead from lukewarm to hot in a day. Salesforce published that comparison on 24 November 2026 and cites its State of Sales Report finding that 92% of salespeople using AI agents say the agents help with prospecting.

The second layer is the conversation. Vibba's argument is that scoring indirect signals still leaves the first qualifying call to a rep, so the volume of calls doesn't drop, it just gets reordered. Conversation-based tools ask about budget, timeline and need directly, in chat or by voice, then hand over a summary instead of a number. CloseBot sits in that second layer and adds the booking step: the agent takes over a chat channel inside your CRM without a migration, qualifies the lead and drives toward an appointment on the calendar.

## CloseBot's three plans and what each one costs

CloseBot sells Free, Business and Agency. The three differ by who operates the agent and how messages get paid for, and the message allowance is the number that decides your bill.

| Plan | Built for | Message cost | What else matters | Start |
| --- | --- | --- | --- | --- |
| Free | Testing an agent, one-person businesses, low volume | 100 messages a month included, then $0.08 per message pay-as-you-go | 1MB knowledge library cap you can't raise; no fee, no commitment | [Open the Free plan](https://closebot.com/plans?fpr=li87) |
| Business | Businesses running their own agents | Message costs sit inside the plan price up to your limit, with wallet-based overage protection beyond it | No agency view, so no re-billing or white-labeling | [See Business plan pricing](https://closebot.com/plans?fpr=li87) |
| Agency | Agencies building done-for-you agent services to resell | **$0.012 per message**, re-billable at whatever markup you set | Client wallets top up through your Stripe, your wallet pays CloseBot, 7-day trial | [Start the Agency trial](https://closebot.com/plans?fpr=li87) |

Three details in that table deserve more than a cell.

**A message is a segment, with one exception.** On the Agent Node, if you unlock the unlimited option to add more tools and longer instructions, CloseBot bills token costs instead of segments. That's the mode that makes an agent feel less scripted, and it's also the one where cost per conversation stops being predictable from the message count.

**Knowledge storage is charged on text, not files.** CloseBot bills the text content you upload, and 1MB of text is roughly 1,000 pages. The Free plan is capped at 1MB with no way to raise it. That's plenty for a single-product FAQ and tight for a business with a real documentation set, so check your library size against the plan before you build.

**Business pricing is tied to the allowance you buy.** There's no single Business fee to compare against a per-lead tool, because message costs are included in the price up to your limit. Get the quote for your own monthly message count, then compare it with the per-lead numbers below.

## Per message or per lead: the same 1,000 leads, priced two ways

QuickOn's grid is the easiest to plan around because the unit is the lead. Free covers 100 leads a month at no cost. Starter is $49 for 1,000 with overage at $0.05 per lead, Growth is $149 for 5,000 with overage at $0.03, and Scale is $499 for 25,000 with overage at $0.02. Enrichment is metered separately, which is the part that turns a clean per-lead price into an estimate.

| Monthly qualified leads | Plan | Subscription | Cost per lead |
| --- | --- | --- | --- |
| 100 | Free | $0 | $0 |
| 1,000 | Starter | $49 | $0.049 |
| 5,000 | Growth | $149 | $0.030 |
| 25,000 | Scale | $499 | $0.020 |

Message billing works on a different axis, and conversation length is the multiplier.

| Messages per conversation | Free-plan overage at $0.08 | Agency plan at $0.012 |
| --- | --- | --- |
| 6 | $0.48 | $0.07 |
| 12 | $0.96 | $0.14 |
| 20 | $1.60 | $0.24 |

Put the tables side by side and the decision rule falls out. Per-lead tools cost three to five cents a lead at volume. A message-billed agent costs eight cents a turn on Free-plan overage, so the same lead runs under ten cents when your agent qualifies in one exchange and closer to a dollar when it takes a dozen turns with objections and follow-up questions. Long consultative conversations are the expensive kind on message billing and the cheap kind on per-lead billing.

Whichever way you buy, the subscription isn't the whole bill. CloseBot's help documentation describes V2 as bring-your-own-key, with Anthropic or OpenAI token costs sitting outside what you pay CloseBot, while the plans page FAQ states that bring-your-own-key isn't allowed for security reasons. Ask support which applies to the plan you're buying, because it decides whether token costs are your line item or theirs. 👉 [Price the Agency plan's per-message rate against your own volume](https://closebot.com/plans?fpr=li87)

## Two questions that sort a qualification tool from a scoring widget

Feature lists in this category look identical by the third vendor demo. Two questions do more sorting than an hour of screenshots.

**What happens when the data is missing?** CloserWin draws the line clearly: scoring ranks opportunities, qualification decides whether the known evidence is enough to move a lead forward. Its stated rule is that unknown information stays unknown, so a blank budget field triggers a follow-up question, a wait or a human review rather than a silent bump in score. Ask every vendor what their system does with a missing field. If the answer is that the model infers it, you're buying an assumption with a number attached.

**Can you see why a lead scored what it did?** QuickOn scores objective criteria deterministically in code and returns a per-criterion breakdown next to the grade, a calibrated confidence level and the buying signals it found. Salesforce's implementation guidance says to check scores against real outcomes at least once a quarter and adjust thresholds when high scorers stop converting. Neither is possible with a single opaque number, so ask to see the reasoning view before you sign anything.

## How CloseBot compares with the other tools in this category

| Tool | How it qualifies | Pricing you can check today | Where it fits |
| --- | --- | --- | --- |
| CloseBot | Chat agent inside your CRM, flow builder plus Agent Node, books appointments | Free $0 with 100 messages, Business plan with a message allowance, Agency $0.012 per message | Chat-led sales and booking, agencies reselling |
| QuickOn | Form, webhook or JS widget, then enrichment and a 10-criterion rubric, then CRM sync | Free 100 leads; $49/1,000; $149/5,000; $499/25,000; enrichment metered | A score plus written reasoning before a rep touches the lead |
| Bland.ai | Voice agent calls the lead seconds after arrival | No public price on the product page | Phone-first sales where speed to lead is the constraint |
| CloserWin | Qualification inside the live conversation, evidence kept separate from the decision | No public price; 1,000 free AI credits | Teams burned by scores built on missing data |
| Vibba | Chat or voice conversation, CRM routing, nurture for unqualified leads | No public price on the product page | Regulated industries that need disclosure review |
| Salesforce Hunter | Outbound agent in Sales Cloud built on Agentforce, creates and updates opportunities | Not covered here | Teams already standardised on Sales Cloud |

The split that matters for a buying decision is conversation-first versus scoring-first. Conversation-first tools cost more per lead, because a real exchange burns messages or minutes, and they produce a summary a rep can act on. Scoring-first tools are cheaper per lead and stop at a ranked list with reasoning attached.

Bland's own page reports an 18.7% lift in qualified transfer rate over human agents at Kin Insurance and 200% higher conversion on qualification calls at MyPlanAdvocate. Those are the vendor's figures, published without third-party verification, and worth treating as directional until you run your own comparison.

## What a rollout actually takes

Salesforce's six implementation steps hold up regardless of which tool you buy: define the ICP, connect every data source the model can read, choose between CRM-native scoring, a standalone scoring tool and a conversational agent, set score thresholds and routing rules, get sales and marketing to agree on what "qualified" means, then review quarterly. The same post sets a realistic timeline. Give it about a quarter of real results before you fine-tune thresholds, and expect go-live speed to depend on how clean your data is.

Regulated industries add a step that rarely appears in vendor comparisons. Vibba's financial advisory client started with website inquiries and only extended its agent to phone qualification after the firm's compliance team reviewed and approved the conversation flow, including the required disclosures. The published outcomes are qualitative, with adviser time on poor-fit calls "substantially reduced" and conversion "improved measurably," and no percentages attached. Budget for that review cycle before you promise the sales team a launch date.

## When a form and a routing rule are the better buy

Three situations where this software is the wrong purchase.

- **Under about 100 inbound leads a month.** Free tiers already cover that volume, and paid plans buy capacity you don't need yet.
- **Your criteria are purely firmographic.** Company size, industry and country are fields in your CRM. A filter and an assignment rule do the same job for nothing.
- **You can't name the three facts that make a lead worth a call.** Every vendor in this list asks for that list during onboarding, and none of them can invent it.

## Questions buyers ask before signing up

**Is it the same as lead scoring?** No. Scoring ranks opportunities; qualification decides whether the evidence is strong enough to advance a lead. A high score on thin data is still a thin lead.

**What does it cost per lead?** Per-lead tools run $0.02 to $0.05 at volume. Message-billed agents run $0.012 to $0.08 per message, so a 6 to 20 message conversation works out to $0.07 to $1.60 depending on plan and length.

**Do I need my own OpenAI or Anthropic key?** It depends on the plan, and CloseBot's own documentation and plans page disagree on this point. Confirm it in writing before you commit to volume.

**How long before it works?** Salesforce puts it at roughly a quarter of live results before thresholds are worth tuning. Plan for a calibration period, not a launch-day win.

## Which plan fits your volume

- A few hundred chat conversations a month for one business: CloseBot Free, then Business once $0.08 overage stops being the cheaper option.
- An agency selling done-for-you agents: CloseBot Agency at $0.012 per message. Run the 7-day trial and check that your client markup covers the message cost plus your build time.
- A predictable per-lead budget with written reasoning attached: QuickOn Growth or Scale, depending on volume.
- Phone is the channel and speed to lead is the bottleneck: Bland.
- Regulated advice: pick the tool, then get the conversation flow approved before it goes live.

Two things to confirm before you pay. Whether AI provider tokens are included or billed to your own key, and whether your knowledge library fits the storage cap on the plan you're choosing, since Free stops at 1MB, roughly 1,000 pages of text.

👉 [Start on CloseBot's Free plan](https://closebot.com/plans?fpr=li87) and see how many messages a real qualification conversation takes before you commit to a paid allowance.
