# CloseBot Database Reactivation: Who Sends the First Text, What Booking Rate Should You Expect, and What Does It Actually Cost? (Plus the 160-Character Rule and the Existing-Customer Trap)

Database reactivation is the cheapest pipeline most businesses already own, because those contacts were paid for once and then left to sit. On a warm list that knows your brand, a multi-message sequence typically produces **30%–40% replies and 2%–5% bookings**. CloseBot's own campaign came in at **40.5% replies (602 of 1,486 contacts)** and **2.8% bookings**, which worked out to 41 demos in nine days. If your sending number was just approved for A2P texting, day one is 50 messages, not 500.

What follows covers the parts that decide whether you get anywhere near those numbers: which side of the system sends the first text, the two character limits that determine whether your copy bills as one message or two, what the plans cost and what the price leaves out, and the one instruction that keeps paying customers from getting a sales pitch.

> **Quick take:** If you're running reactivation from a single CRM account, start on Business. It's listed at $97/month, or $970 billed yearly (about $81/month), with AI replies included up to 100,000 a month and no per-message charge. The free plan gives you 100 replies and one seat, enough to test one campaign on a slice of a list, not enough to work through 2,500 contacts. Agencies billing clients need Agency for the white-label portal and re-billing.
>
> 👉 [See the current CloseBot plans and start the 7-day trial](https://app.closebot.com/a?fpr=li87)

## All CloseBot plans side by side

| Plan | Who it fits | What you get | Price (last published) | Start |
| --- | --- | --- | --- | --- |
| Free | One test campaign on a slice of your list | 100 AI replies/month, 1 seat, 1 agent, 1 MB knowledge storage; $0.08 per reply past the cap | $0 | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| Business | A single business, or one client account | Up to 100,000 AI replies/month, unlimited seats and uploads, no per-message fee | $97/mo, or $970/yr (~$81/mo) | [Open a Business account](https://app.closebot.com/a?fpr=li87) |
| Agency | Agencies reselling agents to clients | White-label client portal, re-billing at your own markup, per-message fee on top | $397/mo as last stated, plus per-message fee | [Get the Agency plan](https://app.closebot.com/a?fpr=li87) |
| Growth | Regulated or high-volume operations | HIPAA, quarterly audits, priority uptime and support | Custom quote | [Request Growth pricing](https://app.closebot.com/a?fpr=li87) |

Two things to know before you compare those numbers to anything else you've read. CloseBot's own pages have quoted different figures for the entry price at different times, so confirm the amount on the checkout screen rather than trusting a screenshot. And there are **no refunds**, which makes the free plan and the 7-day trial the evaluation window, not a safety net after you've been charged.

## What the subscription price leaves out

Business at $970 a year is not the whole bill. CloseBot V2 requires you to connect your own Anthropic or OpenAI API key, and those token costs are yours, separate from anything CloseBot charges. Knowledge library storage includes 1 MB, roughly a thousand pages of text; beyond that you buy add-on storage priced somewhere between $0.10 and $3.00 per MB per month depending on volume. On Agency, a per-message fee sits on top of the subscription, and CloseBot's help documentation has quoted that rate at $0.006 while more recent plan summaries say $0.012. If you're modelling agency margin, check the live rate inside your account first.

For a 2,500-contact campaign, the subscription is the small number. Token spend and the per-message fee scale with conversations, which is another reason to warm up slowly rather than blast the list in week one.

## CloseBot does not send the first text. Your CRM does.

This is the misconception that makes people conclude an AI agent can't run reactivation. CloseBot is a responsive agent: it replies, it follows up, it books, and it does not open a conversation. The first SMS goes out from your CRM, either manually or through a scheduled workflow, and the agent takes over the moment a contact answers. CloseBot's help documentation states it directly, and it changes what you have to build. Half the campaign lives in HighLevel or HubSpot, not in CloseBot.

The workflow settings that matter:

- **Stop on Response: on.** A reply pulls the contact out of the workflow so the agent owns the thread from there, follow-ups included.
- **A fixed sending window.** The Brandpod build used 8:00 AM to 5:00 PM.
- **Weekends on, Fridays off.** Across the 150,000+ messages CloseBot handles daily, Friday is the lowest-engagement day of the week. If your list burns down in a few weeks, skipping Friday costs you almost nothing.
- **Drip spacing.** Divide the minutes in your window by your daily volume. Fifty contacts a day inside a nine-hour window works out to one message roughly every 10 minutes.

At 50 contacts a day, 2,500 leads takes about **10 weeks**. That's not a flaw in the plan; it's the price of a phone number that hasn't been flagged.

Tag the contacts you're messaging. In the Brandpod build the tag was `closebot 2026 q4 dbr`, and the agent's filter only replied to contacts carrying it. The rest of the account stayed clean, and a second campaign later won't bleed into the first. Two more habits from the same build: multiple team users in HighLevel, each with its own number, randomly assigned so sends spread across numbers and CloseBot replies from the same one; and a Random Split action so carriers see variants instead of thousands of identical texts.

## The first text: 160 characters, and the 70-character trap

A single SMS holds 160 characters. Go past that and it bills as two messages or more. The trap is that an emoji, or a curly apostrophe pasted in from a document, flips the whole message into a format that holds only 70 characters per segment. A text that looked short in your draft can still go out twice. Straight quotes, no emoji, count before you load the copy.

Brandpod tested the offer question directly. Both versions went out through a Random Split, half the list each:

**Version A:** "Hi [first name], it's Ruheene from Brandpod. Have you given up on podcasts & stages this year? (Reply STOP to opt out)"
Three hours later, if no reply: "Hi [first name], if podcasts and stages are still a goal for 2027, I have a $50 Brandpod coupon for you. Want it?"

**Version B:** "Hi [first name], it's Ruheene from Brandpod. Have you given up on podcasts & stages this year? If not, I have a $50 coupon. Want it? (Reply STOP to opt out)"

Both ask the same question. The only variable is when the $50 appears. One camp argues a yes/no question lowers the barrier to replying and the agent introduces the offer afterward; the other argues leading with the offer lifts engagement. Both are defensible, which is why you test rather than argue. Compare bookings, not replies.

Expect to send more than one message. In CloseBot's campaign, **38% of the people who eventually replied answered the first text**, the average contact needed **two messages** before replying, and **25% of the people who booked needed a follow-up first**. The follow-up isn't cleanup work. It's where a large share of the bookings live.

## Volume, consent, and disclosure

A newly registered A2P number should start at **50 messages a day**. A number with years of clean sending history can go up to roughly **500 a day**. That's the ceiling, not the target.

Leave scraped lists out entirely. Brandpod had a list pulled from LinkedIn and deliberately excluded it: those people never asked to hear from the company, they drag reply rates down, and they put a brand-new number at risk with carriers. Reactivation works because the contact already knows you. Only message people who gave you their details and agreed to be contacted.

Disclosure is the other compliance piece. The EU requires it, and a handful of US states have bot-disclosure rules, with California's the best known. If you know an AI will handle the replies, adding a line to the first text is the safe default. It costs a little reply rate, so a common refinement is splitting by region: disclosure version for regulated markets, standard version elsewhere. This is general guidance, not legal advice.

## Configuring the agent: five choices that move the numbers

**Start with one agent and plain instructions.** A year ago these agents needed rigid step-by-step objectives. Current models handle the whole conversation from one well-written brief, written the way you'd brief a virtual assistant sitting in your CRM. The Brandpod build used two sections, General Information and Booking, and named every tool and field it wanted used. Split into multiple agents only when a single prompt gets unwieldy.

**Update the timezone before checking availability.** A list that spans regions will otherwise offer Pacific time to a contact in London. One tool call first, then the calendar.

**Route existing customers to Customer Success.** Some of Brandpod's 2,500 contacts were already paying customers. A pitch to someone who already pays you is a cancellation risk, not an upsell. The fix is one instruction: if the contact is an existing user, tag them and book on the Customer Success calendar instead of the sales calendar. That line turns a cold-list mistake into a support check-in, and it's the step worth copying before anything else.

**Teach it to stay quiet.** One instruction covers it: if replying would be awkward, because the person is signing off or just acknowledging a message, don't reply. An agent that always has something to say reads like a machine.

**Set a follow-up cadence and give it a runway.** The Brandpod build used 2 hours, 1 day, 4 days, 1 week, then 1 month after silence, with the agent closing out contacts who said they weren't interested. Length is a cost decision: a month of follow-up across 2,500 contacts is cheap, and across 100,000 it adds up. But CloseBot's aggregate data shows a gap from first contact to booking of **just under a year**, so don't cut the runway to save a rounding error.

The rest of the tool list is unremarkable until you need it: booking, cancel and reschedule actions; update contact for the timezone; update tags so a `human` tag fires a CRM notification when the agent wants a person; Smart FAQ, which says it doesn't know rather than guessing, alerts you, and follows up with that lead once you've supplied the answer; web search for competitor questions, watched closely because the top result may be a competitor's own comparison page.

Test in the portal before you publish, and remember that only publishing puts the agent live. A test lead who says "No, thanks" should get its follow-up set to none rather than a longer pitch. A test lead who wants to book should get a timezone update, a calendar check, conversational time offers, and the discount code if one applies.

## What to watch in the first week

Build the dashboard before the first message goes out. CloseBot's sales agent analytics gives a per-lead funnel: contacts engaged, contacts the AI replied to, bookings, and contacts sitting in follow-up. Week one, read the reply rate. If replies look healthy and bookings lag, the problem is usually in the conversation or the knowledge base, not the opening text. Read transcripts before you rewrite copy.

One more piece of leverage: the same agent can run your website chat. Add a section to the instructions that applies only when a contact carries the reactivation tag, and another that applies only to conversations arriving through the site widget, using CloseBot's channel variable. Once the widget is live, drop the tag filter. One agent, one set of instructions, SMS and chat together.

## Which plan to buy, by situation

- **A few hundred contacts, one test campaign:** the free plan. 100 replies sounds generous until you remember the meter counts AI message responses, and a booking conversation that runs six turns uses six of them. It's a test tier, not a production tier.
- **One business, a list in the thousands, bookings as the goal:** Business at $97/month, or $970 yearly. No per-message fee and no seat limits, which is what you want when a campaign is running for ten weeks.
- **An agency billing clients:** Agency. The white-label portal and re-billing markup are the entire point; the per-message fee is a pass-through you set your own margin on.
- **HIPAA, audits, uptime guarantees:** Growth, priced on a call.

Before you pay, confirm four things. The current entry price, because CloseBot's own pages have disagreed on it. The fact that there's no refund, which makes the 7-day trial your only exit ramp. Whether your CRM can schedule the first send with a stop-on-response trigger, because if it can't, the agent never gets a turn. And your daily send volume against the age of your A2P number, because a new number at 500 a day is how campaigns end before they start.

👉 [Pick the CloseBot plan that matches your list size and start the trial](https://app.closebot.com/a?fpr=li87)
