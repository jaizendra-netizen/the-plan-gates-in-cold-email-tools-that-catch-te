# The plan gates in cold email tools that catch teams out

Two cold email senders can both say "API and webhooks included" and still disagree about which plan you need to use them. That mismatch is the cheapest mistake to avoid, because it is visible before you pay. The [QuickMail vs Smartlead comparison](https://www.onegtmlab.dev/tool-directory/compare/quickmail-vs-smartlead), verified on 25 Oct 2026, spells out where each feature switches on. Here is a walk through the gates.

## Gate one: the API

On QuickMail, Starter at $49 a month has no API and no MCP. Growth at $99 a month is the cheapest plan with full API access. QuickMail's API is GraphQL only, and the raw key goes in the Authorization header with no Bearer prefix.

On Smartlead, Base at $39 a month has no API and no webhooks. Pro, at $94 a month billed monthly, is the cheapest plan with the API. It is a REST API, and the key goes in the query string as api_key, which makes it part of every request URL.

## Gate two: webhooks

This is where the two diverge. QuickMail's event webhooks are on the Agency plan only, at $299 a month. They cover 13 events such as first open, first reply, bounce, unsubscribe and opportunity status, set at organisation level and enabled per workspace. Requests carry no signing secret, so the page advises adding your own token to the URL. Webhook steps inside a sequence do work on other plans.

Smartlead's webhooks start from Pro, the same plan as the API. Events include email sent, opened, clicked, replied and bounced, lead category updated, and mailbox or LinkedIn disconnected, set per user, client or campaign.

So if reacting to replies in real time matters, the entry point to that feature is $94 a month on one and $299 on the other, as the page states.

## Gate three: sending volume

Neither charges per mailbox. Both give unlimited mailboxes; the plan limits are volume and contacts.

- QuickMail: 5,000 emails a month on Starter, 100,000 on Growth and 500,000 on Agency, with uploaded contacts of 1,000, 25,000 and 100,000.
- Smartlead: 6,000 sends a month on Base, 90,000 on Pro, 150,000 on Smart and 500,000 on Prime, with stored contacts of 2,000, 30,000, then unlimited.

Because mailbox count is not a plan limit, it is set by how many sends each mailbox can safely carry. The page notes that its own launch checklist caps every mailbox at 15 sends a day.

## Gate four: the data and the extras

QuickMail has no contact database; it sends to leads you import. Smartlead sells verified prospect emails through SmartProspect, a flat $59 a month on top of Base or Pro, with 50,000 included on Smart and 170,000 on Prime.

Smartlead also sells mailboxes in the app: fresh Google or Outlook ones at $4.50 a month with domains at $13 a year, or pre-warmed ones at $9 a month with domains at $18 a year. QuickMail does not list that and sends through the mailboxes you connect.

Warmup is not a gate on either. QuickMail lists a free AutoWarmer with MailFlow on every plan, and Smartlead includes a warmup pool on every plan, with the tier rising from Foundation on Base to Growth on Pro and Premium on Smart and Prime.

## Limits that affect scripts

QuickMail allows 10 requests per 10 seconds per agency, shared with its MCP server, and returns 429 when exceeded. Its lead mutations take 1 to 100 ids per call. Smartlead documents tiers of 60 or 120 requests a minute shared by all admin keys, and takes up to 400 leads per import request. Up to 25 admin keys share one rate-limit pool.

Both have official MCP servers. QuickMail's is at api.quickmail.com/mcp with OAuth sign-in and is not on Starter. Smartlead's runs over SSE at mcp.smartlead.ai with the key in the URL, and listed 168 tools on the review date.

## Agencies and trials

QuickMail's Agency plan includes 2 workspaces, with $49 a month for each extra. Smartlead's client workspaces with white-label are $29 a month each from Pro, and Prime includes 3 or more.

Neither has a free plan; both give 14-day trials. QuickMail's requires a card, does not auto-subscribe when it ends, and caps you at 100 imported leads and 100 emails a day. Smartlead's needs no card, showed 2,500 sends a month and 1,250 contacts, and had an API key already created.

## Putting it together

The page's summary: choose QuickMail for email plus LinkedIn steps in one sequence, including connection requests and InMails, with unlimited users and LinkedIn accounts at a flat price. Choose Smartlead for the lowest entry price, API and webhooks on the same plan, a lead database in the same app, and white-label agency workspaces.

Pick neither if LinkedIn is your main channel and you run many sender accounts. Either way, clean the list before upload. For related tools, browse the [tool and API directory](https://www.onegtmlab.dev/tool-directory).

Jainendra Ojha, Founder and CEO, OneGTMLab
