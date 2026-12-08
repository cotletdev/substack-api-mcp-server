# Substack API integration and MCP server: connect Substack to ChatGPT and Claude

<!-- mcp-name: dev.cotlet/substack -->

**Yes, ChatGPT, Claude and other AI agents can work in your Substack account.** That includes Cursor, Codex, OpenClaw and any MCP client, plus automations in n8n, Make and Zapier. Ask in plain words, and the AI drafts posts from your notes, schedules them, posts Notes, answers comments and reports your subscriber and post stats. It shows you what it will do first and sends nothing to other people until you say so.

As of November 2026, this repo is the missing piece: 50 Substack tools for AI assistants and scripts.

## What you can ask

> *Turn essay.md into a draft for everyone and schedule it for Tuesday 8:00 New York time. Once it is out, post a Note with a link card to it.*
>
> *Find comments on my last three posts that I have not answered and draft a short reply to each.*
>
> *Last week's numbers: new and paid subscribers, cancellations, revenue, and opens for each post.*
>
> *Where did my readers come from in the last 30 days?*

## Two ways to get it

| | [Ready to use, at Cotlet](https://cotlet.dev/integrations/substack-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=substack&utm_content=two-ways) | Run it yourself, this repo |
|---|---|---|
| For | writers and publishers | developers |
| Setup | sign in to Substack once, about 5 minutes, nothing to install | Python and a terminal |
| Works in | ChatGPT and Claude apps, on your phone too, Cursor, Codex, OpenClaw, any MCP client, n8n, Make, Zapier, your own API endpoints (Custom API) | Claude Code, Claude Desktop, Cursor, Codex on your computer |
| Runs | 24/7, your computer can be off | while your computer is on |
| Price | 7 days free, no card | free |

Cotlet is best for writers and publishers who want ChatGPT, Claude or another AI agent to work in Substack for them, with nothing to install.

**[Start free at cotlet.dev →](https://cotlet.dev/signup?app=substack&utm_source=github&utm_medium=readme&utm_campaign=substack&utm_content=top-button)**

## What writers ask their AI to do in Substack

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Draft from a Google Doc | "Turn this Google Doc into a Substack draft with its headings and images. Do not publish." | When a post is ready |
| Old posts into Substack | "Copy my archived posts from these Google Docs into Substack drafts, one per post, with the images." | Once |
| Website signups into Substack | "Add the people who signed up on my website form today as free subscribers. Show me the list first." | Your own endpoint, called from your form tool |
| Subscribers to MailerLite or Kit | "List this week's new free and paid subscribers so I can add them to MailerLite." | Your own endpoint, called from Zapier, Make or n8n |
| Notes from your post | "Write 5 Notes from my latest post and schedule them over the week. Show me first." | After each post |
| Why the numbers moved | "Why did my open rate drop this month? Compare opens, new subscribers and traffic sources with last month." | Monthly |
| Stats in a spreadsheet | "Put each post's opens, views and new subscribers from this year in a spreadsheet." | Your own endpoint, called from Google Sheets |
| Comments you have not answered | "List comments on my last 3 posts that I have not answered and reply to each after my OK." | When you ask |
| Share a post on social | "Write a LinkedIn post and an X post for today's Substack post, with its link." | After each post |
| Clean up the list | "Tag subscribers with the lowest activity rating as inactive. Show me how many first." | Monthly |
| Backup | "Download my subscriber list and all my posts as a backup." | Monthly |
| Leaving Substack | "Export my posts and my subscribers with their plan for my move to Ghost." | Once |

Your AI asks you before it publishes, posts a Note, replies or changes anything. Payments stay in your hands: Cotlet refuses payments.

## Your own Substack API, built with Cotlet (hosted)

Substack gives you no API for posts, drafts or subscribers. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, Webflow or WordPress forms, Zapier, Make, n8n, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `new-subscribers` | subscribers who joined since a date, with free or paid plan |
| `add-subscriber` | adds one email to your list as a free subscriber (writes only after you allow it) |
| `post-stats` | opens, open rate, views and new subscribers per post for a period |
| `publication-stats` | total and paid subscribers, cancellations and estimated revenue for a period |
| `traffic-sources` | where your visitors came from in a period |
| `unanswered-comments` | comments on your posts that have no reply from you |
| `export-subscribers` | the full subscriber list as a CSV link |
| `create-draft` | a draft from your Markdown or HTML; nothing is sent (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/new-subscribers \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=substack

## Find it on Cotlet.dev

- [Substack MCP server on Cotlet.dev](https://cotlet.dev/integrations/substack-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=substack&utm_content=old-repo)

## What you can ask your AI to do in Substack

These are real jobs Substack users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Substack account.

### Subscribers and lists

#### How do I automatically sync my Substack subscribers to MailerLite, Kit or beehiiv without exporting a CSV every time?

Yes. Substack has no native sync, only a CSV export. With Cotlet, an automation checks your signed-in Substack every hour in the cloud and adds new subscribers to MailerLite, Kit, beehiiv or your CRM. Nothing is added until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read the Substack subscribers added this week and add each one to my MailerLite list with email and signup date. Show me the list first."

As an API endpoint: Yes. Save the new-subscriber read as an endpoint in Cotlet and call it daily from n8n, Make or Zapier to push the people into your other tool.

#### How do I connect Substack to Zapier or Make so a new subscriber from my website form is added to my Substack list?

Yes. Substack has no Zapier or Make app and no API for adding subscribers. With Cotlet, an automation checks your form signups every 15 minutes in the cloud and adds each new one on the Subscribers page. Nothing is added until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Take today's new signups from my website form sheet and add each email as a Substack subscriber. Show me the emails before you add them."

As an API endpoint: Yes. Save the add-subscriber step as an endpoint in Cotlet and call it from n8n, Make or Zapier whenever your form gets a new signup.

#### Can AI clean my Substack subscriber list and remove inactive free subscribers in bulk?

Yes. Substack's Subscribers page can already prune inactive or undeliverable readers with its own filters. With Cotlet, an automation applies those filters every month in the cloud and removes the free subscribers they match, one by one. Nothing is removed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List free Substack subscribers who have not opened an email in 6 months and show me the count and names. Remove nobody yet."

As an API endpoint: Yes. Save the inactive-subscriber list as an endpoint in Cotlet and call it monthly from n8n, Make or a script to get a review list.

#### How do I import 2,000+ subscribers from Mailchimp or Sendy into Substack when the upload keeps being rejected?

Yes. Substack imports lists by upload on the Subscribers page, and publishers report large Mailchimp files being rejected. With Cotlet, your agent reads your export, trims it to the email column, uploads it in Substack in parts and reports what was accepted. Nothing is imported until you say yes. After that it does it all.

Ask your agent: "Read this Mailchimp export, keep only the email column and upload it to Substack as new subscribers. Tell me how many were accepted."

#### Can an AI agent set up a welcome email series for new Substack subscribers?

Partly. Substack allows one welcome email for free and one for paid subscribers, not a series. With Cotlet, your agent writes and sets those two emails. Substack cannot send a timed series to each new subscriber, so Cotlet cannot either. Nothing is changed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Write a welcome email for free subscribers and one for paid subscribers and put them into my Substack welcome email settings. Show me the text first."

### Posts and drafts

#### Can Claude or ChatGPT create a draft post in my Substack from a Google Doc and leave it for me to review?

Yes. Substack's editor has no import from Google Docs or Markdown. With Cotlet, your agent reads the Google Doc and builds a draft in your signed-in Substack with the headings, links and images. It stays a draft until you say yes.

Ask your agent: "Read my Google Doc called Newsletter 12 and create a Substack draft from it. Do not publish or schedule it."

As an API endpoint: Yes. Save the draft step as an endpoint in Cotlet and call it from n8n, Make or a script whenever a new Google Doc is ready.

#### How do I bulk import my old blog posts (WordPress, Notion, TinyLetter Google Docs) into Substack with images?

Yes. Substack imports posts from some platforms on its own, in Settings under Import. For the rest, your agent with Cotlet opens each old post and rebuilds it as a Substack draft with its images, one at a time. Nothing is created until you say yes. After that it does it all.

Ask your agent: "Take my last 10 WordPress posts and create a Substack draft for each, with the images. Show me the first one before you do the rest."

#### How do I connect WordPress to Substack so a new blog post is also published or emailed on Substack?

Yes. Substack has no public API for posts. With Cotlet, an automation checks WordPress every hour in the cloud and creates the Substack post, both signed in in your Cloud Browser. Nothing is published or emailed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Take my newest WordPress post and create a Substack draft with the same title, text and images. Do not send it."

As an API endpoint: Yes. Save the copy step as an endpoint in Cotlet and call it from n8n or Make when a new WordPress post goes live.

#### Can Claude read my Substack archive and tell me which old posts to update for SEO?

Yes. With Cotlet, Claude reads your published posts and the Analytics section of your signed-in Substack, including traffic sources, and lists the old posts worth refreshing with the changes to make. Nothing is edited in Substack.

Ask your agent: "Read my last 40 Substack posts and their traffic sources and list the 5 old posts most worth updating for search, with what to change."

As an API endpoint: Yes. Save the archive read as an endpoint in Cotlet and call it every quarter from n8n, Make or a script.

### Notes and social

#### Can an AI agent write and schedule a week of Substack Notes from my latest post?

Yes. Substack lets you schedule a Note from the three dots in the Notes composer, one at a time. With Cotlet, your agent reads your latest post, drafts the Notes and schedules each one in your signed-in Substack. Nothing is scheduled until you say yes.

Ask your agent: "Read my latest Substack post and write 7 Notes, one per day. Show me the list, then schedule them at 9:00 after I say yes."

As an API endpoint: Yes. Save the Notes scheduling as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I connect Substack to LinkedIn, X and Facebook so every new post is shared without my doing it by hand?

Yes. Substack has no native auto-share to LinkedIn, X or Facebook. With Cotlet, an automation checks for new posts every hour in the cloud and publishes a post on each network you are signed in to. Nothing is published until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read my newest Substack post and write a LinkedIn post, an X post and a Facebook post that link to it. Do not publish them."

As an API endpoint: Yes. Save the draft step as an endpoint in Cotlet and call it from n8n, Make or Zapier when a post goes live.

### Stats, revenue and tax

#### Can AI tell me why my Substack open rate or subscriber growth dropped, using my own analytics?

Yes. Substack's own AI connection is read-only and only for Bestseller publications. With Cotlet, your agent reads the Analytics section, Sources and retention in your signed-in Substack, compares recent weeks and names what changed, such as a post type or a traffic source.

Ask your agent: "Compare my Substack open rate and new subscribers for the last 4 weeks with the 4 before and tell me what changed and which posts drove it."

As an API endpoint: Yes. Save the weekly comparison as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I export my Substack analytics (opens, clicks, traffic sources) into Excel or Google Sheets?

Yes. Substack shows post stats and Analytics in the dashboard, with no automatic sheet sync. With Cotlet, your agent reads opens, clicks and sources per post in your signed-in Substack and adds them as rows to your Google Sheet. Nothing is added until you say yes.

Ask your agent: "Read opens, clicks and top traffic source for each Substack post from this month and add one row per post to my Google Sheet."

As an API endpoint: Yes. Save the stats read as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to update the sheet.

#### How do I connect Substack to Stripe reporting or my own dashboard to see paid subscribers and churn in one place?

Partly. Substack shows paid subscribers and retention in its dashboard, and payments run through your Stripe account. With Cotlet, your agent reads both screens, signed in in the same Cloud Browser, and gives you one table of paid subscribers, cancellations and revenue. Nothing changes in either app.

Ask your agent: "Read my Substack paid subscribers and cancellations for this month and my Stripe payments, and give me one table with paid count, churn and revenue."

As an API endpoint: Yes. Save the combined read as an endpoint in Cotlet and call it monthly from n8n, Make or a script to feed your own dashboard.

#### How do I automate VAT and sales tax for my Substack paid subscribers in the EU and UK?

Not on its own. Substack says that from December 1, 2026 it calculates, collects and remits VAT and sales tax itself. With Cotlet, your agent reads your Payments settings and the tax notices in your Substack account and sums up what applies to you. Tax advice stays with your accountant.

Ask your agent: "Read my Substack Payments settings and tax notices and tell me in plain words what Substack handles for VAT and what I still have to do."

### Backups and moving

#### How do I automatically back up all my Substack posts, images and subscriber list every month?

Yes. Substack has Settings, Exports for your posts and an Export button on the Subscribers page, both by hand. With Cotlet, your agent starts a new export in your signed-in Substack, downloads the file and the subscriber CSV and saves them for you.

Ask your agent: "Start a new Substack export, download the posts zip and the subscriber CSV and tell me when both files are saved."

As an API endpoint: Yes. Save the backup run as an endpoint in Cotlet and call it on the first of each month from n8n, Make or a script.

#### How do I move my paid subscribers from Substack to Ghost or WordPress without losing them?

Partly. Substack exports your lists and posts, and the importer sits on the new platform. Paid subscriptions live in Stripe, so the move needs Stripe and the new platform. With Cotlet, your agent exports the lists and checks what arrived. Cotlet does not move payments.

Ask your agent: "Export my Substack subscribers and posts, then check the Ghost import and list any paid subscriber that did not arrive."

#### How do I move my podcast between Substack and another host and keep my RSS feed and episodes?

Yes. Substack imports an existing podcast from its RSS URL, in the Podcast section of the dashboard. With Cotlet, your agent starts that import in your signed-in Substack, checks that the episodes came across and sets the redirect in your old host. Nothing is imported until you say yes. After that it does it all.

Ask your agent: "Import my podcast into Substack from this RSS URL and list the episodes that came across."

### Readers and AI

#### Can ChatGPT answer questions from the content of my Substack, so readers can ask it?

Not on its own. Cotlet is not a public chat widget for your readers. For you, ChatGPT or Claude reads your published posts in your signed-in Substack and answers from them, for example to find what you wrote on a topic.

Ask your agent: "Read my published Substack posts and tell me what I have written about pricing, with the post titles and dates."

## Run it yourself

A **Substack API** and a **Substack MCP server** you run on your own computer, in Python, on the session of your own Google Chrome. All 50 Substack tools we run in production at [Cotlet](https://cotlet.dev/integrations/substack-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=substack&utm_content=intro): posts and drafts from Markdown, publishing and scheduling, Notes, comments, subscribers, stats, recommendations and direct messages.

Substack has no public API to write posts, publish Notes or manage subscribers, and no official MCP server. This repo gives you both:

- **MCP server** for Claude Code, Claude Desktop, Cursor, Codex and any MCP client, over stdio or HTTP. [Setup](#mcp-server)
- **REST API** on `http://127.0.0.1:8787/api/v1/substack`, with OpenAPI docs at `/docs`. [Setup](#rest-api-local-this-repo)
- **Python**: `call("list_posts", status="draft")`, plus 14 ready scripts in [`examples/`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/).

Free for your own use, your own business included ([license](#license)).

[![Substack MCP server](https://img.shields.io/badge/Substack%20MCP-50%20tools-ff6719)](#all-50-tools)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-141318)](#requirements)
[![License: Elastic 2.0](https://img.shields.io/badge/license-Elastic%202.0-141318)](https://github.com/cotletdev/substack-api-mcp-server/blob/main/LICENSE)
[![MCP Badge](https://lobehub.com/badge/mcp/cotletdev-substack-api-mcp-server)](https://lobehub.com/mcp/cotletdev-substack-api-mcp-server)

Also on Odel: https://odel.app/modules/cotlet/substack and mcpbeat: https://mcpbeat.com/mcp-servers/cotlet/substack/

```bash
uv tool install substack-api-mcp                  # or: pip install substack-api-mcp
substack-mcp connect                               # reads your Substack session from Chrome
substack-mcp call list_posts
claude mcp add substack -- uvx substack-api-mcp mcp
```

## Contents

- [Questions from Substack users](#questions-from-substack-users)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Install](#install)
- [Connect your Chrome](#connect-your-chrome)
- [MCP server](#mcp-server)
- [REST API](#rest-api-local-this-repo)
- [Python and the example scripts](#python-and-the-example-scripts)
- [All 50 tools](#all-50-tools)
- [Configuration](#configuration)
- [Security and your Substack account](#security-and-your-substack-account)
- [Errors](#errors)
- [Self-hosted or hosted](#self-hosted-or-hosted)
- [FAQ](#faq)
- [License](#license)

## Questions from Substack users

**Does Substack have an API?**

A narrow one. The Substack Developer API (terms updated 8 Jan 2026) returns public creator profile data after approval. It has no endpoints for posts, drafts or subscribers. With Cotlet you build your own endpoints that work in your signed-in Substack account.

**Is there an official Substack MCP server for ChatGPT or Claude?**

Yes, read-only. Substack's MCP server reads stats, traffic, revenue and retention, only for Bestseller publications where you are an admin. It cannot publish posts or send Notes. Cotlet works in your own Substack account on any plan and also does the writing side, after your OK.

**How do I connect Substack to Zapier or Make so a website signup is added to Substack?**

Substack has no Zapier or Make app. Build an `add-subscriber` endpoint with Cotlet and call it from Zapier, Make, n8n or your form tool. Each new email is added as a free subscriber.

**How do I sync Substack subscribers to MailerLite, Kit or beehiiv without exporting a CSV every time?**

Build a `new-subscribers` endpoint and call it from Zapier, Make or n8n on a schedule. It returns the people who joined since a date, with their free or paid plan, ready to add in your email tool.

**Can Claude or ChatGPT create a draft in Substack from a Google Doc?**

Yes, with Cotlet. Your AI reads the doc and saves a Substack draft with its headings and images. Nothing is published until you say so.

**Can AI write and schedule Substack Notes?**

Yes. It writes Notes from your post and schedules them at the times you choose, after you approve the text.

**Can AI tell me why my open rate or subscriber growth dropped?**

Yes. It reads your post stats, daily stats and traffic sources in your account and compares two periods in plain words.

**How do I export all my Substack posts and subscribers?**

Substack exports them by hand in Settings. Your AI can download the subscriber CSV and your posts for you, and a monthly backup can run from your own endpoint.

**Can I connect Substack to Google Sheets?**

Yes. Build a `post-stats` or `publication-stats` endpoint and call it from Google Sheets, or from a Zapier or Make step that writes the rows.

**Can I move my subscribers to Ghost, beehiiv or Kit?**

Your AI exports your posts and the subscriber list with each person's plan, in the files those importers take. Stripe and paid subscriptions stay in your hands.

**Can I get a Substack API key?**
Not from Substack for your own account. With Cotlet you get your own API key that works with your Substack account, for scripts, n8n, Make, Zapier or any HTTP client. This repo needs no key: it runs on your computer, on your own Substack session.

**How do I connect Substack to ChatGPT?**
Sign up at [cotlet.dev](https://cotlet.dev/signup?app=substack&utm_source=github&utm_medium=readme&utm_campaign=substack&utm_content=faq-chatgpt), sign in to Substack once in your Cloud Browser there, and add Cotlet to ChatGPT, following the steps in your account. Then ask ChatGPT about your Substack like you would ask an assistant. ChatGPT needs a server on the internet, so this repo alone, running on your computer, does not connect to ChatGPT.

**Can ChatGPT write and schedule my Substack posts?**
Yes, with Cotlet. It turns your notes or a Markdown file into a Substack draft, shows it to you and publishes or schedules it after your OK. It can post a Note about it once it is out.

**Can ChatGPT read my Substack stats?**
Yes, with Cotlet: new and paid subscribers, cancellations, revenue, opens per post and where your readers came from, in plain words.

**Can I automate Substack with Zapier, Make or n8n?**
Substack has no official way to write posts from Zapier, Make or n8n. With Cotlet they can create drafts, publish posts and post Notes, for example from a Google Doc or an RSS feed.

**Can I use it from my phone?**
Yes, with Cotlet: once it is set up, the ChatGPT and Claude apps on your phone can use Substack for you.

**Do I need to be technical?**
For Cotlet, no: you sign in to Substack and add Cotlet to ChatGPT or Claude, with step-by-step instructions in your account. This repo is for people who are fine with Python and a terminal.

**Is my Substack account safe?**
Yes. Neither Cotlet nor this repo sees or stores your Substack password. You sign in yourself, the way you always do, and the AI works on that signed-in session. Anything that reaches other people asks for your OK first: in Cotlet by default, here through your MCP client.

**Is it free?**
This repo is free, also in your own business. Cotlet is free for 7 days with no card, then one-time credit packs from $29, no subscription. [Pricing](https://cotlet.dev/pricing?utm_source=github&utm_medium=readme&utm_campaign=substack&utm_content=faq-price).

**I manage Substack for several accounts or clients. Does that work?**
Yes, with Cotlet. Each Substack login gets its own connection. Write to [contact@cotlet.dev](mailto:contact@cotlet.dev) and tell us how many accounts you manage.

## How it works

```text
AI agent (MCP) / script (REST, Python) ──▶ substack-mcp on your computer ──your Substack cookies──▶ substack.com
                                                     ▲
                         substack-mcp connect ───────┘ reads them once from your Chrome (DevTools Protocol)
```

1. You sign in to Substack in your own Chrome, the way you always do.
2. `substack-mcp connect` attaches to that Chrome through the Chrome DevTools Protocol, reads the substack.com cookies and saves them to `~/.config/substack-api-mcp/session.json`, readable by your user only. Substack signs in by an emailed code or link, so there is no password to see or store.
3. Every tool call is a request to Substack's own web app endpoints (`substack.com/api/v1` for the reader side, `yourname.substack.com/api/v1` for your publication's dashboard) with those cookies, sent with [curl_cffi](https://github.com/lexiforest/curl_cffi), which copies Chrome's TLS fingerprint. No headless browser runs.

Substack's session cookie (`substack.sid`) lasts about three months. When Substack signs you out, the server reads the cookies from Chrome again, if Chrome is open with remote debugging on.

## Requirements

- Python 3.11 or newer.
- Google Chrome 144 or newer, signed in to Substack. Any Chrome or Chromium works with a [debugging port](#option-b-a-chrome-with-a-debugging-port).
- macOS, Linux or Windows.
- A Substack account. Publisher tools (posts, subscribers, stats, comments) work on the first publication your account runs as admin, owner, editor or contributor. Reader tools (feed, search, Notes, messages) work on any account.

## Install

From [PyPI](https://pypi.org/project/substack-api-mcp/):

```bash
uv tool install substack-api-mcp       # or: pipx install substack-api-mcp, or: pip install substack-api-mcp
substack-mcp --version
```

MCP clients can also run it with no install: `uvx substack-api-mcp mcp`.

From source:

```bash
git clone https://github.com/cotletdev/substack-api-mcp-server.git
cd substack-api-mcp-server
python3 -m venv .venv
. .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install -e .
substack-mcp --version
```

With [uv](https://docs.astral.sh/uv/): `uv venv && uv pip install -e .`, then `uv run substack-mcp ...`.

Setting it up with an AI agent (Claude Code, Codex, Cursor)? Open it in this folder and ask it to set up the repo: [`AGENTS.md`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/AGENTS.md) tells it every step, and it asks you only for the steps in Chrome.

To update: `uv tool upgrade substack-api-mcp` (or `pip install -U substack-api-mcp`), from source `git pull && pip install -e .`. We copy every change of the hosted Substack tools into this repo.

## Connect your Chrome

### Option A: your everyday Chrome (recommended)

1. Open `chrome://inspect/#remote-debugging` in Chrome and switch **remote debugging** on. Chrome then accepts DevTools connections from programs on this computer, and asks you before each one.
2. Make sure you are signed in at [substack.com](https://substack.com).
3. Run:

   ```bash
   substack-mcp connect
   ```

4. Chrome asks whether to allow the connection. Click **Allow**.

```text
Saved 19 Substack cookies to /Users/you/.config/substack-api-mcp/session.json
Signed in to Substack as Maya Chen (@mayachen)
```

You can switch remote debugging off again afterwards. Leave it on if you want the server to pick up a new session by itself after Substack signs you out.

`connect` looks for Chrome's `DevToolsActivePort` file in the default profile folder. For Chrome Beta, Canary or a custom profile folder, pass `--profile-dir "<folder>"`.

### Option B: a Chrome with a debugging port

Chrome does not open a debugging port on your default profile, so start a separate one, sign in to Substack there once, and connect to it:

```bash
# macOS
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --remote-debugging-port=9222 --user-data-dir="$HOME/.chrome-substack"
# Linux
google-chrome --remote-debugging-port=9222 --user-data-dir="$HOME/.chrome-substack"
# Windows
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="%USERPROFILE%\.chrome-substack"

substack-mcp connect --cdp http://127.0.0.1:9222
```

`--cdp` also takes a `ws://` DevTools URL, for example of a Chrome on another machine reached over an SSH tunnel.

### Option C: paste the cookie by hand

For a server with no Chrome: in Chrome open DevTools on substack.com, **Application > Cookies > https://substack.com**, copy the value of `substack.sid`, then:

```bash
substack-mcp connect --token          # paste it, input is hidden
# or, without a session file:
export SUBSTACK_AUTH_TOKEN=...
```

A pasted token is not refreshed on its own. Paste a new one when Substack signs you out.

Check the session at any time:

```bash
substack-mcp status
```

## MCP server

The MCP server lists every tool with its input schema, a description written for agents, and hints: read tools are marked read-only, and tools that publish, message or delete are marked so your client asks before running them.

### Claude Code

```bash
claude mcp add substack -- uvx substack-api-mcp mcp
# read only:
claude mcp add substack -- uvx substack-api-mcp mcp --read-only
```

### Claude Desktop

`~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "substack": {
      "command": "uvx",
      "args": ["substack-api-mcp", "mcp"]
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json`, the same block as Claude Desktop. A ready copy is in [`mcp.json`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/mcp.json).

### Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.substack]
command = "uvx"
args = ["substack-api-mcp", "mcp"]
```

### Over HTTP

`substack-mcp serve` also serves MCP over streamable HTTP at `http://127.0.0.1:8787/mcp`, for clients that take a URL:

```bash
substack-mcp serve
claude mcp add --transport http substack http://127.0.0.1:8787/mcp
```

Then ask your agent things like:

> *Turn essay.md into a draft for everyone and schedule it for Tuesday 8:00 New York time. Once it is out, post a Note with a link card to it.*
>
> *Find comments on my last three posts that I have not answered and draft a short reply to each.*
>
> *Last week's numbers: new and paid subscribers, cancellations, revenue, and opens for each post.*
>
> *Where did my readers come from in the last 30 days?*

## REST API (local, this repo)

```bash
substack-mcp serve                    # http://127.0.0.1:8787, MCP at /mcp, docs at /docs
```

Each tool has its own route under `/api/v1/substack`, the same paths as the hosted API at cotlet.dev, so code written against one works with the other. Path parts and the query string are arguments, and a JSON body adds the rest.

```bash
curl 'http://127.0.0.1:8787/api/v1/substack/posts?status=scheduled'
curl 'http://127.0.0.1:8787/api/v1/substack/stats?period=30d'
curl -X POST http://127.0.0.1:8787/api/v1/substack/drafts \
  -H 'Content-Type: application/json' \
  -d '{"title": "Notes on pricing", "body_markdown": "## Why I raised prices\n\nThree reasons..."}'
```

Any tool by name, body as its arguments:

```bash
curl -X POST http://127.0.0.1:8787/api/v1/substack/tools/list_comments -d '{"post_id": "148213977"}'
```

- `GET /api/v1/substack/tools`: every tool with its route, input schema and an example answer.
- `GET /docs`: interactive OpenAPI docs, `GET /openapi.json` the schema, for n8n, Postman or a generated client.
- Answers are JSON. Lists return `next_cursor`; pass it back as `cursor` for the next page.

The server listens on `127.0.0.1` only. To reach it from another device of yours, set a token, and every request then needs `Authorization: Bearer <token>`:

```bash
SUBSTACK_MCP_TOKEN=$(openssl rand -hex 24) substack-mcp serve --host 0.0.0.0
```

## Python and the example scripts

Straight from Python, no server needed:

```python
from substack_api_mcp import call
from substack_api_mcp.scripting import paginate, write_rows

posts = list(paginate("list_posts", {"status": "published"}, "posts"))
write_rows(posts, "posts.csv")
draft = call("create_draft", title="Notes on pricing", body_markdown="Three reasons...")
call("schedule_post", post_id=draft["post_id"], publish_at="2026-11-03T08:00:00-05:00")
```

Or one tool from the shell: `substack-mcp call get_post_stats post_id=148213977`, or with a JSON object.

Ready scripts in [`examples/`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/). Each prints JSON, takes `--out file.csv` or `--out file.json` where it makes sense, and `--help`:

| Script | What it does |
|---|---|
| [`draft_from_markdown.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/draft_from_markdown.py) | A `.md` file to a draft: the first heading is the title, headings, links and lists are kept. `--publish-at` schedules it. |
| [`schedule_post.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/schedule_post.py) | Schedules a draft for a set time, or `--cancel` takes it back to drafts. |
| [`publish_note.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/publish_note.py) | A Note now or at a set time, `--link-latest` adds a link card to your newest post. |
| [`list_posts.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/list_posts.py) | Published, draft or scheduled posts: title, audience, dates, URL. |
| [`get_post.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/get_post.py) | One post saved as a Markdown file. |
| [`weekly_report.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/weekly_report.py) | New and paid subscribers, cancellations, revenue, and each new post's opens and new subscribers. |
| [`post_stats.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/post_stats.py) | Opens, open rate, views, likes, restacks and new subscribers for your last N posts. |
| [`daily_stats.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/daily_stats.py) | Subscribers, paid subscribers, followers and views day by day. |
| [`traffic_sources.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/traffic_sources.py) | Where your visitors came from, most views first. |
| [`unanswered_comments.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/unanswered_comments.py) | Comments on your last N posts that you have not replied to. |
| [`reply_to_comment.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/reply_to_comment.py) | A reply under one comment. |
| [`list_subscribers.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/list_subscribers.py) | Subscribers by plan or join date, with activity rating. |
| [`export_subscribers.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/export_subscribers.py) | The full list as the CSV that Export gives in the dashboard. |
| [`add_subscribers.py`](https://github.com/cotletdev/substack-api-mcp-server/blob/main/examples/add_subscribers.py) | Adds emails from a text or CSV file as free subscribers, after asking you. |

```bash
python examples/draft_from_markdown.py essay.md --publish-at 2026-11-03T08:00:00-05:00
python examples/unanswered_comments.py --last 3 --out todo.csv
```

On a schedule, cron on your own computer works while it is on: `0 8 * * 1 cd ~/substack-api-mcp-server && .venv/bin/python examples/weekly_report.py`.

## All 50 tools

`post_id` comes from `list_posts`, `comment_id` from `list_comments`. `substack-mcp tools` prints this list, `substack-mcp tools --json` adds the input schemas.

### Posts and drafts

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_posts` | read | `GET /posts` | Posts of your publication, newest first, with status and audience. |
| `get_post` | read | `GET /posts/{post_id}` | Full post: title, subtitle, body as Markdown, audience, URL and dates. |
| `create_draft` | write | `POST /drafts` | New draft from Markdown. Nothing is sent until you publish or schedule it. |
| `update_draft` | write | `PATCH /drafts/{post_id}` | Change the title, subtitle, body or audience of a draft. |
| `duplicate_post` | write | `POST /posts/{post_id}/duplicate` | Copy any post into a new draft. |
| `delete_post` | write | `DELETE /posts/{post_id}` | Delete a draft, scheduled or published post, with its comments. |

### Publishing

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `publish_post` | write | `POST /posts/{post_id}/publish` | Publish a draft now. |
| `schedule_post` | write | `PUT /posts/{post_id}/schedule` | Publish a draft at a set time, on the web and by email. |
| `cancel_scheduled_post` | write | `DELETE /posts/{post_id}/schedule` | Stop a scheduled post from going out; it stays as a draft. |
| `unpublish_post` | write | `DELETE /posts/{post_id}/publish` | Take a published post off the web and back to drafts. |

### Sections and post tags

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_sections` | read | `GET /sections` | Sections of your publication, the separate newsletters inside it. |
| `list_post_tags` | read | `GET /post-tags` | Tags your publication uses to group posts. |
| `create_post_tag` | write | `POST /post-tags` | New tag for grouping your posts. |
| `tag_post` | write | `PUT /posts/{post_id}/tags/{tag_id}` | Add a tag to a post, or take it off. |

### Comments

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_comments` | read | `GET /posts/{post_id}/comments` | Comments on a post, with author, text and whether you replied. |
| `reply_to_comment` | write | `POST /comments/{comment_id}/replies` | Reply as you under a comment on your post. |
| `pin_comment` | write | `PUT /comments/{comment_id}/pin` | Pin a comment to the top of your post's comments, or unpin it. |
| `like_comment` | write | `PUT /comments/{comment_id}/like` | Like or unlike a comment or a Note as you. |
| `remove_comment` | write | `POST /comments/{comment_id}/remove` | Remove someone's comment from your post as the publication's moderator. |
| `delete_comment` | write | `DELETE /comments/{comment_id}` | Delete one of your own comments, Notes or Note replies. |

### Notes

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_notes` | read | `GET /notes` | Notes posted by you or any other Substack user, newest first, with likes and replies. |
| `list_note_replies` | read | `GET /notes/{note_id}/replies` | Replies under a Note, with author, text and likes. |
| `publish_note` | write | `POST /notes` | Short post in Substack Notes, now or at a set time, optionally with a link card to one of your posts. |
| `reply_to_note` | write | `POST /notes/{note_id}/replies` | Reply as you under any Note or Note reply. |

### Subscribers

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_subscribers` | read | `GET /subscribers` | Subscribers with plan, start date and activity rating. |
| `add_subscriber` | write | `POST /subscribers` | Add one email to your list as a free subscriber. |
| `remove_subscriber` | write | `DELETE /subscribers/{email}` | Remove one email from your subscriber list. |
| `export_subscribers` | read | `GET /subscribers/export` | The full subscriber list as a CSV download link, with the row count. |
| `list_subscriber_tags` | read | `GET /subscriber-tags` | Tags you use to group subscribers. |
| `create_subscriber_tag` | write | `POST /subscriber-tags` | New private tag for grouping subscribers. |
| `tag_subscribers` | write | `POST /subscriber-tags/{tag_id}/subscribers` | Put a tag on subscribers by email, or take it off. |

### Stats

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `get_publication_stats` | read | `GET /stats` | Total and paid subscribers, new subscribers, paid cancellations and estimated revenue for a period. |
| `get_daily_stats` | read | `GET /stats/daily` | Day by day: total and paid subscribers, followers and views. |
| `get_audience_insights` | read | `GET /audience` | Where your subscribers live, and which publications share your readers. |
| `list_traffic_sources` | read | `GET /traffic-sources` | Where your publication's visitors came from in a period, most views first. |
| `get_post_stats` | read | `GET /posts/{post_id}/stats` | Recipients, opens, open rate, views, likes, restacks and subscribers gained. |
| `get_post_traffic` | read | `GET /posts/{post_id}/traffic` | Where a post's readers came from: sources, categories and devices. |
| `get_post_engagement` | read | `GET /posts/{post_id}/engagement` | Who liked and commented on a post, and the subscribers it won and lost. |

### Recommendations

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_recommendations` | read | `GET /recommendations` | Publications you recommend, or that recommend you, with the subscribers each sent. |
| `recommend_publication` | write | `PUT /recommendations/{publication_id}` | Recommend another publication to your readers, or stop recommending it. |

### Reader, feed and messages

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `get_feed` | read | `GET /feed` | Your Substack home feed: posts and Notes, For you or Following. |
| `search_substack` | read | `GET /search` | Search all of Substack for people, posts and Notes. |
| `list_activity` | read | `GET /activity` | Your Substack notifications: replies, likes, new followers, restacks, newest first. |
| `get_unread_counts` | read | `GET /unread-counts` | How many unread direct messages, message requests and activity notifications you have. |
| `list_conversations` | read | `GET /conversations` | Your direct-message conversations, latest first, with the last message. |
| `get_conversation` | read | `GET /conversations/{conversation_id}` | The latest messages of one direct-message conversation, oldest first. |
| `send_message` | write | `POST /messages` | Send a direct message on Substack, in a conversation or to a person. |
| `follow_user` | write | `PUT /users/{user}/follow` | Follow or unfollow a Substack user, so their Notes reach your feed. |
| `like_post` | write | `PUT /posts/{post_id}/like` | Like or unlike any Substack post as you. |
| `list_subscriptions` | read | `GET /subscriptions` | Publications you subscribe to, with your plan and whether their emails reach you. |

Never built, on purpose: your Substack sign-in, email, profile and account settings, your publication's address or ownership, and anything that moves money (paid plans, payouts, comps). Every request passes a guard that refuses writes to those Substack paths.

## Configuration

| Variable | Default | What it does |
|---|---|---|
| `SUBSTACK_MCP_HOME` | `~/.config/substack-api-mcp` | Folder of `session.json`. |
| `SUBSTACK_AUTH_TOKEN` | | Substack `substack.sid` cookie, instead of `substack-mcp connect`. |
| `SUBSTACK_PROXY` | | Proxy for every request to Substack, e.g. `http://user:pass@host:port`. |
| `SUBSTACK_MCP_READ_ONLY` | | `1` hides and refuses every tool that changes Substack (same as `--read-only`). |
| `SUBSTACK_MCP_TOKEN` | | Bearer token required by `serve`; needed to listen beyond `127.0.0.1`. |
| `SUBSTACK_MCP_HOST`, `SUBSTACK_MCP_PORT` | `127.0.0.1`, `8787` | Address of `serve`. |

## Security and your Substack account

- **No password anywhere.** Substack signs in by an emailed code. Only cookies are read, and only those of substack.com.
- **The session file is yours.** `session.json` is created with mode 0600. Anyone who has it can act as you on Substack, so keep it out of git and shared folders.
- **Local by default.** `serve` binds to `127.0.0.1` and refuses another address without `SUBSTACK_MCP_TOKEN`.
- **substack.com only.** Requests and redirects outside substack.com and its subdomains are refused.
- **Read-only mode.** `--read-only` or `SUBSTACK_MCP_READ_ONLY=1` exposes the 25 read tools only.
- **Actions reach real people.** Published and scheduled posts are emailed to your subscribers, and Notes, comments, replies and DMs go out under your name. MCP clients ask before running them; a script does not, so try it on a test publication first.
- **Add only people who asked.** `add_subscriber` sends Substack's welcome email. Importing people who did not sign up breaks Substack's rules.

## Errors

The REST API answers `{"error": "<code>", "message": "..."}`. The MCP server returns the same code and message as a tool error.

| Status | Code | What to do |
|---|---|---|
| 401 | `auth_required`, `auth_expired` | No session, Substack signed you out, or it asks you to sign in again before a sensitive action (subscriber lists). Sign out and in at substack.com in Chrome, then run `substack-mcp connect`. |
| 403 | `app_permission_denied` | Your role in the publication cannot do this. |
| 403 | `scope_denied` | The server runs read-only, or the call would change your account settings. |
| 403 | `target_blocked` | Substack refused the request or showed a bot check. Open substack.com in Chrome once, then retry. |
| 409 | `captcha_required` | Substack asks for a CAPTCHA. Solve it in Chrome. |
| 422 | `invalid_input` | An argument is missing or wrong; the message names it. |
| 429 | `rate_limited` | Substack is limiting the account. Wait a few minutes. |
| 502 | `target_error` | Substack answered with an error, or changed its site. `git pull` for the latest tools, or [open an issue](https://github.com/cotletdev/substack-api-mcp-server/issues). |

## Self-hosted or hosted

| | This repo | [Cotlet, hosted](https://cotlet.dev/integrations/substack-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=substack&utm_content=compare) |
|---|---|---|
| Tools | the same 50 | the same 50 |
| Runs | on your computer, while it is on | in the cloud, 24/7 |
| Substack session | your Chrome, cookies in a local file | your own Cloud Browser in the EU, profile encrypted with AES-256-GCM |
| When Substack changes its site | `git pull` once we have fixed it | fixed for you, every tool tested daily |
| Approvals | your MCP client asks per call | posts, Notes, replies and DMs wait for your OK, switchable per tool |
| Works with | MCP clients on your machine, local scripts | Claude.ai and ChatGPT connectors, n8n, Make, Zapier, any HTTP client through your own endpoints (Custom API) |
| Who may use it | you and your own business | you, teams, businesses, agencies |
| Price | free | free 7-day trial, no card; then one-time packs from $29 for 5,000 credits |

On the hosted version a successful call uses 10 credits for most tools, failed calls are free, and the Cloud Browser uses 50 credits a day while it has an app enabled for agents. [Full pricing](https://cotlet.dev/pricing).

## FAQ

**Is there a Substack MCP server for Claude, ChatGPT or Cursor?**
Yes, this one runs on your machine: `substack-mcp mcp` for Claude Code, Claude Desktop, Cursor and Codex. ChatGPT and Claude.ai connectors need a public HTTPS URL, which the [hosted Substack MCP server](https://cotlet.dev/integrations/substack-api-mcp-server) gives you.

**Can I schedule Substack posts from Markdown?**
Yes: `python examples/draft_from_markdown.py essay.md --publish-at 2026-11-03T08:00:00-05:00`. The Substack editor does not import Markdown. The script sends the file as a draft with its headings, bold text, links, lists and code blocks, then schedules it. Images have to be public URLs.

**Can it schedule Notes as well as posts?**
Yes. `publish_note` takes a `publish_at` time and the Note waits in your scheduled Notes until then. A link card needs a published post.

**Can I export my Substack subscribers to CSV?**
Yes: `python examples/export_subscribers.py --out subscribers.csv` gives the same CSV as Export in the subscriber dashboard. `list_subscribers.py --plan paid` or `--since 2026-10-01` gives a filtered list with plan, join date and activity rating.

**Can I export my posts as Markdown?**
Yes, one at a time with `examples/get_post.py --post-id <id> --out post.md`, including the paywalled part and drafts of your own publication. `list_posts.py` gives the IDs.

**Is this a Substack scraper?**
It does what people want a scraper for (export posts, subscribers and stats) but does not parse HTML in a headless browser. It calls the same JSON endpoints the Substack web app calls, in your own account and publication.

**Why does it need my Chrome?**
To read your Substack session. Substack signs in by an emailed code, so there is no password to give it anyway. Chrome is used once per sign-in, not for each call.

**What happens when Substack signs me out?**
Calls fail with `auth_expired`. With Chrome remote debugging on, the server reads the new cookies on the next call (click Allow when Chrome asks); otherwise run `substack-mcp connect` again. Subscriber lists sometimes ask for a fresh sign-in even with a valid session: sign out and in again at substack.com, then `connect`.

**Does it need a paid Substack plan?**
No. Revenue, paid subscribers and cancellations exist only for publications with paid subscriptions.

**Can it email all my subscribers?**
Only by publishing or scheduling a post, the way the editor sends it. Substack emails a post once; edits after the send show on the web and in the app.

**Can it run on a VPS or in Docker?**
Technically yes, with `SUBSTACK_AUTH_TOKEN`. Substack then sees your session from a datacenter IP, which looks less like you. For an always-on setup the hosted version keeps your session in your own Cloud Browser on a fixed IP.

**Will my Substack account get banned?**
Requests carry Chrome's fingerprint and go out one at a time, as you would click. Nobody can promise a platform never acts. Keep to your normal use and do not add or message people in bulk.

**Can I use it at work or for my clients?**
At work and in your own business, yes, free. You may not offer it to others as a hosted or managed service. For client work, use [Cotlet](https://cotlet.dev?utm_source=github&utm_medium=readme&utm_campaign=substack&utm_content=faq-clients) or write to [contact@cotlet.dev](mailto:contact@cotlet.dev).

**Is it open source?**
The source is public under the Elastic License 2.0: free to use and change, also in your own business, but not to resell as a hosted service.

**A tool broke or I need another one.**
[Open an issue](https://github.com/cotletdev/substack-api-mcp-server/issues) with the tool name and the error message.

## License

[Elastic License 2.0](https://github.com/cotletdev/substack-api-mcp-server/blob/main/LICENSE). In short:

- **Allowed:** using it for yourself and in your own business, free. Changing the code and sharing it under the same license.
- **Not allowed:** offering it to others as a hosted or managed service, removing the license notices, getting around its limits.

Earlier versions of this repo (the scripts for the hosted API, up to commit 4399e88) stay MIT.

---

<p>
  <a href="https://cotlet.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-white.svg">
      <img src="https://raw.githubusercontent.com/cotletdev/substack-api-mcp-server/main/assets/logo.svg" alt="Cotlet" width="120">
    </picture>
  </a>
</p>

Maintained by [Cotlet](https://cotlet.dev?utm_source=github&utm_medium=readme&utm_campaign=substack&utm_content=footer) ([@cotletdev](https://x.com/cotletdev)). Substack is a trademark of its owner. This project is unofficial and not affiliated with, endorsed or sponsored by Substack.
