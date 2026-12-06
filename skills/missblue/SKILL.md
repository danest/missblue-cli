---
name: missblue
description: Send and read iMessages from the user's Miss Blue business numbers with the mb command line. Text a customer, reply in a conversation, check whether a message was delivered or read, look up whether a number has iMessage, add contacts to Apple Contacts and tag them, manage webhooks, verify a customer's phone number by a code they text in, make a Text us button for a website, and run campaigns (announcements to a list, scheduled messages, automations and how they are doing, A/B tests of their texts, lists and tags). Use when the user asks to text, message, iMessage, follow up with, blast, announce to, schedule a message for, automate messages to, A/B test messages to, or read replies from customers or contacts through Miss Blue, to verify a phone number or add a text us button to a site, or mentions mb or missblue.
---

# Miss Blue

Staff can set up organization-owned Twilio SMS overflow and browser calls with
`mb staff-organizations` and `mb twilio`. Use a staff login. Configure from a
private file: `mb twilio --organization <id> --action configure --env-file .env`.
The file contains TWILIO_ACCOUNT_SID, TWILIO_API_KEY_SID, TWILIO_API_KEY_SECRET,
and TWILIO_AUTH_TOKEN; chmod 600 it and keep it ignored by git. Never paste
secrets into tool arguments, logs, screenshots or pull requests. Use actions
`numbers`, `import`, `limits`, `enable`, `disable`, `voice-setup`, `voice-number`
and `status`; `mb help` lists required fields. Connecting a number
replaces its inbound callbacks. Select the intended organization and project.
iMessage gets new conversations first; Twilio handles new overflow conversations.
Replies, scheduled messages and follow-ups keep their original sender.
`mb carrier-limits` says what T-Mobile's daily cap and the organization's T-Mobile
allowance are holding on the Twilio lines, until when, and each line's queue; a held
text's `waiting.held_for` says `tmobile_cap` or `tmobile_allowance`.

Miss Blue sends real iMessages, with SMS as a fallback, from the user's own business
numbers. `mb` is its command line. Every command prints JSON.

## Before anything else

Run `mb whoami`.

- **Not signed in:** run `mb login`. It opens the user's browser and waits until they
  approve (up to 10 minutes). Show them the code it prints. Never ask the user to paste
  an API key or a token into the chat. If they use a key, it belongs in the
  `MISS_BLUE_API_KEY` environment variable, set by them.
- **No project chosen** (commands answer "no project chosen"): list them with
  `mb workspaces` and `mb projects --workspace <id>`, ask the user which one, then run
  `mb use <project id>`. `--project <id>` on a single command works elsewhere once.
- `mb numbers` shows the numbers this project can send from.

## Common tasks

Send a message. With one number it is used; with several, pass `--from` with a number id
from `mb numbers`:

    mb send --to +15555550100 --text "Your table is ready"
    mb send --to +15555550100 --file receipt.png

Reply in a conversation: find it with `mb threads`, read it with
`mb thread --chat-id <chat_id>`, then `mb send --to <chat_id> --text "..."`.

Check what happened after sending:

    mb message --id <message id>     # its delivery: when it was sent, delivered and read
    mb problems                      # everything that failed or is still waiting

Look up whether a number is known to have iMessage: `mb lookup +15555550100`.
Contacts: `mb contacts`, `mb contact-add`, `mb contact`, `mb forget --id <id>`.

## The basics

Add a contact. It is saved to the project and queued for Apple Contacts on the project's
numbers, so Messages there shows their name instead of the number. `mb contact` shows each
number as queued, then synced, or failed and why:

    mb contact-add --handle +15555550100 --first-name Ada --last-name Lovelace
    mb contact --handle +15555550100
    mb contact-sync --handle +15555550100     # push again to a number that did not take it

`--no-sync` keeps a contact in Miss Blue only. Then tag them, message them, and see what
happened:

    mb tag --tag vip --handles +15555550100
    mb send --to +15555550100 --text "Hi Ada, your order is ready" --wait delivered
    mb message --id <message id> --wait read --timeout 10m

`--wait` takes `sent`, `delivered` or `read`, and stops at its `--timeout` (a minute unless
you say, ten at most) with an error that says where the message got to. After
`mb send --wait` the message was accepted even when the wait runs out. Read receipts only appear
if the recipient has them turned on, so `read` may never come; say so rather than waiting
again. Their reply is in `mb thread --chat-id <chat_id>`: the send's answer carries the
chat_id, and `mb threads` lists conversations, newest first.

To give somebody a link to a conversation, use its `url` (`https://missblue.dev/c/...`), which
`mb send`, `mb threads` and `mb thread` print beside `link_code`. Pass it on as it is; do not
build one. It opens only for people allowed to read that conversation. A first message to
somebody new that is still waiting for its number has no link yet; `mb threads` lists it once
it has gone. Webhooks carry the same link as `data.conversation.url`.
Webhooks: `mb webhooks`, `mb webhook-add --url https://...`, `mb deliveries --id <id>`.
Who has been answering: `mb activity --days 7` (needs a signed-in person, not a key).

## Campaigns

An announcement is one message to many people. Draft it, which sends nothing and prints a
preview, then send it only after the user says yes to that preview:

    mb announce --text "We open at nine from Monday" --list "Spring customers" --tag vip
    mb announce --text "…" --list "Spring customers" --from auto   # every number, each person from theirs
    mb announce-send --id <announcement id> --confirm

Schedule one message for later, at the recipient's local time with their UTC offset:

    mb schedule --to +15555550100 --text "See you tomorrow" --at 2026-10-02T09:00:00-05:00 --time-zone America/Chicago

Automations answer a keyword, or message somebody when they join a list or get a tag. They
are created switched off:

    mb automation-create --name Hours --keyword hours --text "Open 9 to 5, Monday to Friday"
    mb automation-create --name Welcome --tag new-customer --text "Welcome!" --wait 2d --follow-up "Any questions?"
    mb automation --id <id>          # the steps, and who switching it on reaches
    mb automation-on --id <id>

For a sale or offer with a deadline, give it a start and an end time instead of switching it
by hand. At its end it switches off, stops everybody partway through, and calls off the texts
they had queued, so nothing goes after the deadline:

    mb automation-schedule --id <id> --starts-at 2026-12-01T09:00:00-05:00 --ends-at 2026-12-01T23:59:00-05:00
    mb automation-schedule --id <id> --ends-at none     # clear the end, keep the start
    mb automation-off --id <id> --call-off-queued       # off now, queued texts called off too

When somebody buys, report it so the text that won the sale is credited (the last text the
project sent them in the 7 days before). Each automation's results and `mb automations` then
show sales per step and version. Once per order id, so a retry is safe; `--stop-runs` takes the
buyer out of the project's automations and `--tag` tags them:

    mb conversion --handle +15555550100 --order-id 10423 --amount 747.00 --stop-runs --tag bought
    mb conversions-summary --from 2026-11-24     # what texts sold, by automation and announcement
    mb conversions --source none                 # purchases no text was credited with

Who is waiting on a reply (`mb threads --unreplied`) leaves out conversations whose last message
needs no answer (a reaction, "ok", "thanks", "I'm driving") and ones somebody resolved. For a
reply desk, waiting at least 4 minutes, with what they said, who wrote our last message, any
reply already scheduled to them, and their time zone:

    mb threads --unreplied --since 2026-12-03T12:00:00Z --before 2026-12-03T17:56:00Z \
      --include pending,contact,last_outbound,scheduled,place --limit 500

One person's messages: `mb messages --contact +15555550100`. A photo with no words has text ""
and its files in `attachments`; download one with `GET /v1/messages/{id}/attachments/{attachment_id}`.

Before a launch, read every version on your own phone, filled in for a saved contact:

    mb test-send --to +15555550199 --as +15555550100 --announcement <id>
    mb test-send --to +15555550199 --as +15555550100 --automation <id> --step 1 --label

If it is cut off, don't run it again at once: versions still on their way answer duplicate_send.

To have the project's webhooks told (`conversation.waiting`) when somebody has waited 15 minutes:

    mb setting --name waiting-alert --value 15

A flow can answer the replies it expects at once (a yes, a no, a price question), leaving the rest
to a person. Each rule answers a person once; a stop never matches:

    mb automation-update --id <id> --reply-rules '[{"name":"yes","when":"yes","after_step":1,"reply":"Here you go: {{ link }}"},{"name":"price","when":"any_of","words":["price","how much","cost"],"reply":"It is $99 for the month."}]'

A list or tag automation sends from Auto unless you pass `--from <number id>`: each person
gets the best of the project's numbers when their first message goes. A reply ends that
person's run (`--stop-on-reply false` keeps it going). The follow-up only goes to people who
have not answered since the message before it; `--follow-up-if` picks another condition
(`not_replied`, `replied_since_last`, `replied`), and the two that wait for a reply need
`--stop-on-reply false`. Change one thing at a time with `mb automation-update --id <id>`
and only that flag, for example `--stop-on-reply false` or `--from auto`.

Who an automation leaves out: a new list or tag automation skips anybody who wrote to the
project in the last 7 days, since they are already talking to you (`--skip-recent-days 14`
changes it, `off` turns it off). `--skip-texted-hours 24` also leaves out anybody the project
texted in the last 24 hours, or has a text on its way to, so a second campaign does not text
them again the same day; `mb announce --skip-texted-hours 24` does the same for an
announcement, skipping them as each comes to be sent. `--exit-tags paid,booked` keeps anybody
with one of those tags out, takes them out the moment one is added, and stops anybody already
in it who carries one before their next message. `mb announce --exclude-tags refund,complaint`
leaves out anybody carrying one of those tags, when it is drafted and again as each text goes.
Tag an outside list (refunds, chargebacks, active plans) with `mb tag` first. `mb setting --name
one-automation-at-a-time --value on` keeps anybody partway through one automation out of
list and tag automations until it finishes. Before tagging somebody, or when nothing went
to them, `mb automation-status --handle +1555...` says which automations they are in, how
the last ones ended and why, and whether each automation would start for them.

Announcements, scheduled messages and automation steps are Liquid, filled in for each person
at the moment that message sends. `{{ contact.first_name }}`, `{{ contact.last_name }}` and
`{{ contact.name }}` come from their contact, and so do the contact's own fields, as
`{{ contact.custom.product }}` (or `{{ contact.custom["Checkout link"] }}` for a name with a
space). Always give a variable a `default:` fallback, so somebody with nothing saved reads
"Hi there" rather than "Hi ,":

    mb automation-create --name "Cart reminder" --tag cart-abandoned --text 'Hi {{ contact.first_name | default: "there" }}, your {{ contact.custom.product }} ({{ contact.custom.amount }}) is still waiting: {{ contact.custom.checkout_link }}' --wait 1d --follow-up 'Still thinking it over, {{ contact.first_name | default: "there" }}? {{ contact.custom.checkout_link }}'
    mb contact-add --handle +15555550100 --first-name Ada --field product="Blue hoodie" --field amount='$48' --field checkout_link=https://shop.example/c/91

Once it is on, tagging somebody `cart-abandoned` starts it for them. `--field` sets those
fields and keeps the others; `--field name=` with nothing, or only spaces, after the `=`
removes one. A field changed before a follow-up sends is what the follow-up says. The
fields a project's contacts have are listed with the variables at
`GET /v1/projects/{id}/templates/variables`. `mb send` text goes exactly as typed: it is
not filled in.

Links can say which text sent a visitor. `mb link-tagging --on --domains coreagerx.com`
tags every `https://` link to the project's own domains (and their subdomains) as each
message is sent, whatever sends it: `utm_source=sms`, `utm_medium=text`, `utm_campaign`
(the announcement's title or the automation's name; over 30 characters it is cut and
ends in four characters of its id; none for a one-off) and `utm_content` (`step-2-b` for a flow's step and version, `version-b` for an
announcement's).
A parameter the link already has is kept, another domain's link is never touched, and
nothing personal goes in the address. `mb announce` and `mb automation` show the links as
they will be sent (`links_as_sent`); `mb send --no-tag-links` and `mb schedule
--no-tag-links` send one message's links as written.

Keep an automation to business hours with `--hours 08:00-18:00 --days mon-fri`: Eastern
time unless you pass `--time-zone America/Chicago` (or the recipient's zone), every day
unless you pass `--days`. What starts it still starts it at any time; a message due outside
the hours waits until they next open, and first contacts are still paced inside them.
`mb automation-update --id <id> --any-time` clears the hours.

Finding what people said by meaning, not exact words: `mb meaning-search --q "not losing weight"
--per-person` lists who texted something that means it, closest first. Add `--check` to have an AI
model keep only those that truly say it, each with why and whether they are still waiting on a
reply (seconds; use it before building a list or tag). A check also searches other ways of saying
it (the model writes up to six, half saying what happened rather than the request; add your own with `--also "I want my money back|refund me"`, or
`--no-expand` for only yours) and reads on while results keep matching, up to 1,000; it says how
many it read and why it stopped. `--tag refund-asked --dry-run` says how many people it would tag;
without `--dry-run` it tags them (starting any automation that listens for the tag). It runs on the organization's own OpenAI or
OpenRouter key, billed by that provider; `mb ai` shows the settings and `mb ai-models --kind check`
the models. Without a key or with search by meaning off, it says so: an admin sets them up.

Checking a list before texting it: `mb number-check --file leads.csv --out checked.csv` says
which numbers are real, mobile or landline, and their carrier (a lookup for each never looked
up, about $0.0015, kept 90 days; `--no-lookup` for free answers only). Landlines and numbers not
in service are marked so nothing texts them. `mb contact-import --file contacts.csv
--check-numbers` imports a CSV (a phone column, a name or first_name/last_name column, every
other column a custom field), skipping numbers that cannot be texted.

Who has been texted and by what: `mb people` lists a project's people (contacts, anybody
texted or who wrote, list members, tagged) with their texts, replies, campaigns
(`--campaigns`), tags, line type and carrier. Filters combine: `--never-texted`,
`--not-texted-since 7d`, `--got automation:<id>`, `--not-got automation:<id>`, `--replied
true`, `--tag`, `--not-tag`, `--list`, `--line-type mobile`, `--carrier t-mobile`. `--all
--out people.csv` writes a spreadsheet. `mb people-summary` counts them (texted, never
texted, replied, opted out, carriers); `mb people-campaigns` says what each automation and
announcement reached and who wrote back after. `mb person --handle +1555...` is one person
with every campaign that got them; `--handles +1555...,+1555...` asks about up to 1,000 people
in one call. `mb people-to-list --to-list "Never texted" --never-texted` puts everybody
matching on a list in one call (an automation on that list messages them, so it needs
`--confirm` after the user says yes).

Lists and tags: `mb lists`,
`mb list-create --name Spring`, `mb list-add --list Spring --handles +1555...,+1555...`,
`mb tags`, `mb tag --tag vip --handles +1555...`, `mb untag`, `mb list-remove`. Who is on
one: `mb list-members --list Spring --all`, `mb tag-people --tag vip --all` (without `--all`,
one page of `--limit` up to 1000, then `--cursor <next_cursor>`). What is queued or running:
`mb announcements`, `mb scheduled` (`--status pending`, `--from`/`--to`, `--recipient`,
`--all`, or `--id <id>` for one), `mb automation-runs --id <id>`.
`mb automation-stop --handles +1555...,+1555...` (or `--file buyers.csv`) takes people out of
every automation they are in and calls off what each had waiting; add `--id` (one, or several
separated by commas) to narrow it. `mb automation-enroll --id <id> --handles +1555...,+1555...`
(or `--file`) starts one automation for people now, whatever its trigger, and says for each
whether it started or why not; `--dry-run` asks without starting anybody. `mb tag` answers
the same way for every automation the tag starts (`starts`).

How an automation is doing, and which of its texts got the replies:

    mb automation-stats --id <id>              # the last 30 days; --days 90, or --all
    mb automation-replies --id <id> --step 4   # who answered step 4, what they said, and a link

`automation-stats` gives each send step's sent, delivered, read (opened), replied and opted
out, with a reply rate and an opt-out rate, and how people's runs ended. Read receipts only
come from people who have them turned on, so read is at least that many, never a rate.
A reply counts for a step when that step's message was the last thing sent to that person
before they wrote, within a week (not after a message from the team or an announcement),
and each person counts once however many texts they send. Opted out counts only replies
that opted them out; a STOP to a project that handles opt-outs itself shows as `said_stop`.
An automation older than the record of which step sent each message is counted from then
(`from_recorded_since`).
`automation-replies` lists every text, newest first; for more, run the `next` it prints.

### A/B tests

A message can have two to ten versions (A to J), to learn which one gets replies (and which
one makes people opt out). `--text` is version A; add `--text-b`, `--text-c` and `--weights`
(each version's share, A first, adding up to 100; an even split unless given). For more than
three, pass versions B onward as `--versions '["B text", "C text", "D text"]'` instead of
`--text-b`/`--text-c` (and `--follow-up-versions` for a follow-up):

    mb automation-create --name Tour --tag toured --text "Thanks for coming by!" --text-b "Want a second look?" --weights 50,50 --wait 1d --follow-up "Still thinking it over?" --follow-up-b "Happy to set up another visit."
    mb announce --text "Open house Saturday." --text-b "Come see it Saturday?" --list Leads --test-first 20% --pick-after 4h
    mb announce --text "Sale ends tonight" --versions '["Last call: 20% off", "Still want it?", "Final hours"]' --list Leads

In an automation each person is given a version the first time they reach a message with
versions, and keeps it: somebody on B hears B's follow-up too (A where a message has no B).
An announcement divides its list by the weights when it is drafted; with `--test-first` it
sends the versions to that share of the list, waits `--pick-after` from when the last of
them went, then sends everybody else the version with the best reply rate, leaving out one
with clearly more opt-outs.

`mb automation-stats` puts each tested step's versions side by side and says whether one is
ahead: "B gets more replies (18% vs 11%), and opt-outs are about the same." Under 30 people
reached per version it says "Not enough yet", and a gap too small to be sure is "about the
same". Say that plainly; never call a winner the stats do not call. Then, if the user wants:

    mb variant-use --automation <id> --step 1 --letter B       # everybody reaching step 1 gets B
    mb variant-weights --automation <id> --step 1 --weights 70,30
    mb variant-use --announcement <id> --letter B               # the rest of an announcement

`variant-use` sends that version to everybody who reaches the step from now on, including
people given another version earlier. `variant-weights` works on the first step with
versions only (later steps follow its split): people already given one keep it. Every
version's results stay. `automation-update --text` replaces the steps and ends a test.

## Phone verification and the website button

Confirm a customer holds their phone: they text a six-digit code to your number, so no first
message is spent on a stranger. `mb verify` returns the code, `sms_link` (Messages with the
code typed) and `url` (a page with the code, a QR code and an Open Messages button):

    mb verify --reference user_123 --phone +15555550100
    mb verification --id <id>        # pending, verified (verified_phone), expired, cancelled
    mb verifications                 # the latest, and which numbers can take codes
    mb verify-cancel --id <id>

Only a text that is the code and nothing else counts, and only on dedicated iMessage
numbers. Pass `--phone` when you have one: then only that phone completes it.

A Text us button for a website, so visitors text first: `mb text-us-button --name "Hippo"`
prints the script tag to paste before `</body>`. Nothing is sent.

## Rules

- Only message people who expect to hear from this business: its customers, and people
  who asked. Never send marketing to a list the user has not confirmed.
- Show the user the exact text and the recipients, and get a yes, before sending to more
  than one person or to anybody who has not messaged this number before.
- First contacts (people who have never messaged the number) are limited per number per
  day, 50 by default, and spaced out. A send may be accepted and held; that is expected.
  Do not try to get around the limit.
- Every message counts toward its number's daily total, and a send past it is held until
  the day has room, unless it answers somebody who has written to the number: that goes
  now by itself. `mb send --manual` goes now, as a person typing in the inbox would: use
  it only for one message the user asked to send now, never for a list, a loop or anything
  you are sending on your own. It still counts toward the day, and opt-outs, blocks and the
  new-people limit still apply.
- What you send is marked as written by AI (`author: ai`): the inbox shows "AI" on it and
  the team analytics count it under AI, not under the person whose login you use. When the
  user dictated the words and wants it as theirs, pass `--author me`. With an API key, an
  integration sending for a rep passes `--author <their email>`.
- The server honours STOP and other opt-outs. A refused send to somebody who opted out
  is final: do not retry it from another number. If they write back afterwards, you may
  answer them one to one with `mb send`; campaigns and automations still skip
  them until they text START.
- When somebody asks you to stop, in any words ("stop texting me", "not interested, take
  me off", "wrong person, leave me alone"), run `mb opt-out --handle <them> --note "<what
  they said>"` straight away, before anything else, and do not message them again. It is
  safe to run when Miss Blue already caught it: it answers `already: true` and changes
  nothing. `mb block --handle <them>` blocks somebody across the organization, whether or
  not they are a saved contact.
- Before any announcement, run `mb announce` and show the user the text and the preview:
  how many people it reaches, how many are first contacts, and who is left out. Send with
  `mb announce-send --confirm` only after they explicitly say yes to that number. The same
  goes for `mb automation-on --include-existing`, and for `mb list-add` or `mb tag` when an
  automation starts on that list or tag: those commands refuse without `--confirm`, and the
  refusal says why. Never pass `--confirm` on the user's behalf.
- Never automate messages to people who have not opted in to hearing from this business.
  An automation on a list or tag messages everybody who is added to it later, too.
- Schedule for the recipient's local time, not the user's or your own: morning where they
  are, not in the middle of their night. Pass the time with their UTC offset for that date.
- Explain first-contact pacing when it applies: people who have never messaged the number
  go out at up to 50 a day per number (the preview gives the real figure), spaced a few
  minutes apart, so a large first announcement takes days. That is expected, not a fault.
  A project's first announcement, and its first automation that writes to people first,
  wait for a person at Miss Blue to read them. On Auto the pace is per number, so the
  preview from `mb automation` counts every number Auto can use.
- If an automation shows a `number_note`, tell the user what it says: its number left the
  project, and it moved to another of the project's numbers or was switched off.
- In an A/B/C test, show the user every version before sending: each is a message people
  get. Run `mb variant-use` or `mb variant-weights` only after the user asks, and report the
  verdict as the stats say it, including "Not enough yet".
- `--allow-duplicate` is only for a deliberate repeat. Do not use it to push a message
  through.
- Never send a message again because `--wait` ran out or it is still pending: it was sent,
  or is waiting for its number, and goes out on its own. Check it with `mb message --id`.
- Never print, paste or read aloud an API key, a token, or
  `~/.config/miss-blue/credentials.json`.
- After sending, check `mb problems` (or `mb message --id <id>`) and tell the user plainly
  what failed and why.

## With MCP

If Miss Blue is connected as an MCP server (`mb mcp`), the same commands are tools of the
same names. Use whichever you have; the rules above apply either way.

## Every command

Generated from this mb build, so it matches what `mb help` lists. Flags use dashes on the command line; the MCP tool of the same name takes the same arguments with underscores.

### mb staff-organizations

Staff: list organizations for administration.

### mb twilio

Staff: configure an organization’s Twilio connection, project numbers, SMS limits and calling. Connecting a number replaces its incoming webhook; confirm the organization and number first.

- `--organization <string>` Required. Organization UUID; staff login required.
- `--action <string>` Required. status, configure, connect, enable, disable, numbers, import, limits, voice-setup or voice-number.
- `--env-file <string>` Private dotenv file containing TWILIO_ACCOUNT_SID, TWILIO_API_KEY_SID, TWILIO_API_KEY_SECRET and TWILIO_AUTH_TOKEN. Alternative to credentials_file.
- `--credentials-file <string>` Local private JSON file with account_sid, api_key_sid, api_key_secret and auth_token. Secrets are never printed. Do not pass secrets as arguments.
- `--voice` Include incoming/outgoing phone calls in connect-all setup.
- `--number <string>` Miss Blue number UUID for limits or voice-number.
- `--phone-sid <string>` Twilio PN SID to import.
- `--project <string>` Project UUID in this organization.
- `--new-contact-limit <number>` New people per rolling 24 hours.
- `--daily-message-limit <number>` All messages per rolling 24 hours.
- `--interval-ms <number>` Minimum milliseconds between sends.
- `--enabled` Enable voice for the selected number.

### mb whoami

What this key is, and which project it holds.

### mb numbers

The numbers this project holds.

### mb send

Send an iMessage.

- `--to <string>` Required. Phone number, Apple ID email, or a chat_id.
- `--text <string>` The message. Optional only when sending a file.
- `--from <string>` Number id to send from. Defaults to your only number.
- `--file <string>` A file to send. Uploaded first, then sent.
- `--allow-duplicate` Send although the same text went there moments ago.
- `--manual` Send now like a person typing in the inbox: not held by the line's daily total. Opt-outs, blocks and the new-people limit still apply. Use for one-off human-initiated sends, not bulk.
- `--no-tag-links` Send this one's links as written, when the project tags links (`mb link-tagging`).
- `--author <string>` Who wrote it: ai, automated, or with an API key a project member's email (their name shows on it and the team analytics credit them). me sends it as your own. An AI agent's sends (the MCP server, Claude Code) are ai unless this says otherwise; MISS_BLUE_AUTHOR sets a default.
- `--wait <string>` Wait until it is `sent`, `delivered` or `read`, then print it. Exits with an error if that has not happened in time.
- `--timeout <string>` How long --wait waits: 90s, 5m. A minute by default, at most 10 minutes.

### mb threads

Conversations, most recent first. With --unreplied, who is waiting on a reply: their latest message came in and needs an answer (not a tapback, an auto-reply or a bare "ok" to a statement, nor somebody blocked, opted out or resolved).

- `--unreplied` Only conversations waiting on a reply.
- `--since <string>` Only conversations active at or after this time (RFC 3339).
- `--before <string>` With --unreplied: only those whose latest message is at or before this time (RFC 3339), so waiting at least that long; or the last page's next_before, to read on.
- `--include <string>` Comma-separated: pending (what they said since our last message, and ours, with what wrote it), contact (saved contact, opt-out standing), last_outbound (our latest text to them on any number), scheduled (a reply already scheduled to them), place (their state and time zones).
- `--search <string>` A number, part of one, a saved name, or words from the conversation.
- `--limit <number>` 1 to 500 a page.

### mb thread

Every message in one conversation.

- `--chat-id <string>` Required. From `threads`.

### mb messages

Messages across this project's numbers, newest first, with how many match (`total`): narrow by what sent them (an automation, its step and version, an announcement) and by the words they say. A search is counted to 50,000; `total_capped` says there are more.

- `--search <string>` Words the message says, case aside: 3 to 200 characters.
- `--automation <string>` Only what this automation sent (its id).
- `--step <number>` With --automation: one step, by its number in the flow, from 1.
- `--variant <string>` With --automation or --announcement: one version, A to J.
- `--announcement <string>` Only what this announcement sent (its id).
- `--source <string>` What wrote it: automation, announcement, scheduled, api, console, mac, contact_card or reply_rule.
- `--contact <string>` Only messages with this person: their number or address, as sender or recipient.
- `--direction <string>` inbound or outbound.
- `--status <string>` pending, sent, delivered, read, failed or received.
- `--since <string>` From this time (RFC 3339), inclusive.
- `--until <string>` To this time (RFC 3339), inclusive.
- `--limit <number>` 1 to 200, default 50.
- `--offset <number>` How many to skip, for the next page.

### mb feed

New messages on this project's numbers as they arrive, oldest first, each once: pass the last call's next_cursor as --after, and --wait to hold the call open until something comes. For an integration that reads replies; what happens to a message later (delivered, read) is in its webhooks.

- `--after <string>` Where to start: the last call's next_cursor, or a time (2026-12-01T09:00:00Z). Absent: from now.
- `--wait <number>` Seconds to wait for something new, 0 to 25.
- `--direction <string>` `inbound` or `outbound`.
- `--limit <number>` 1 to 200, 100 by default.

### mb meaning-search

What people texted in, found by what it means rather than its exact words ("not losing weight" finds "the scale hasn't moved"), closest first, on your organization's own OpenAI or OpenRouter key. With --check, an AI model also searches other ways of saying it, then reads the results, as far as they keep matching (up to 1,000), and keeps only those that truly say it, each with why and whether they are still waiting on a reply: seconds, and accurate, for building a list or tag. --tag then tags who it kept (--dry-run says how many first). --per-person keeps each person's closest text.

- `--q <string>` Required. What to look for, in plain words: "asked about the price", "wants to cancel".
- `--check` Have an AI model read the results and keep only true matches (not the opposite, not only the same subject), each with why. It reads on while they keep matching, up to 1,000. Waits for it: seconds, a minute or two for a thousand.
- `--also <string>` With --check: other ways people say it, searched too, separated by | ("I want my money back|refund me"). At most 5.
- `--no-expand` With --check: search only your words (and --also), not the other phrasings the model writes.
- `--tag <string>` With --check: tag everybody it kept (starts the automations that listen for the tag).
- `--dry-run` With --tag: say how many people would be tagged, and tag nobody.
- `--per-person` Each person once, by their closest text.
- `--limit <number>` 1 to 200: 50 by default. With --check, the most matches to keep: 1 to 1,000, 200 by default.
- `--min-score <string>` Leave out texts less close than this, 0 to 1. Around 0.5 and up is usually about the same thing.
- `--since <string>` Only texts sent in at or after this time (2026-11-01T00:00:00Z).
- `--until <string>` Only texts sent in at or before this time.
- `--number <string>` Only texts to this number (its id).

### mb ai

Your organization's AI settings: whose key (OpenAI or OpenRouter, its last four characters), the search and check models, whether search by meaning is on, and how many texts it has read. Every AI feature runs on your own key and is billed by your provider; Miss Blue adds nothing.

### mb ai-models

The AI models your provider offers now, the recommended one first and then newest first, with prices: --kind embedding (what search reads texts with, the default) or check (what checks results).

- `--kind <string>` `embedding` (default) or `check`.

### mb message

One message, including when it was sent, delivered and read, and the Mac build that handled it.

- `--id <string>` Required. The message id.
- `--wait <string>` Wait until it is `sent`, `delivered` or `read`. Exits with an error if that has not happened in time.
- `--timeout <string>` How long --wait waits: 90s, 5m. A minute by default, at most 10 minutes.

### mb workspaces

The businesses you belong to.

### mb projects

The projects in a workspace.

- `--workspace <string>` Required. Workspace id, from `workspaces`.

### mb activity

Who has been answering a project's numbers, and how much.

- `--project <string>` Project id, from `projects`. The chosen project by default.
- `--days <number>` How far back to count. 1 to 365, 30 by default.

### mb member-activity

One person: what they sent, who to, and the messages.

- `--project <string>` Project id, from `projects`. The chosen project by default.
- `--user <string>` Required. Whose work to report, from `activity`.
- `--days <number>` How far back to count. 1 to 365, 30 by default.

### mb problems

Sends that failed, or are still waiting for a Mac.

- `--only <string>` `queued` or `failed`.

### mb number-check

Whether numbers are real, mobile or landline, and on which carrier, before texting them: a Telnyx lookup for each never looked up (about $0.0015, kept 90 days, free after), and their shape for the rest. Landlines and numbers not in service are marked so nothing texts them.

- `--handles <string>` Phone numbers, separated by commas. Or --file.
- `--file <string>` A CSV or text file of numbers: the column named phone, number, mobile or handle, or else the first.
- `--no-lookup` Only what is already known and the numbers' shapes: free, nothing asked.
- `--out <string>` Write every row to this CSV file and print the counts.

### mb contact-import

Import contacts from a CSV: a phone (or handle) column and a name (or first_name and last_name) column; every other column is a custom field. Each contact is added to Apple Contacts on the project's lines. With --check-numbers, landlines and numbers not in service are skipped.

- `--file <string>` Required. The CSV, with a header row.
- `--check-numbers` Check every number first (as number-check) and skip what cannot be texted.

### mb contact-fields

Set custom fields on many of the project's contacts at once, kept with the fields they have; never sent to Apple Contacts. --to with --field puts the same fields on each; --file reads a CSV with a phone (or handle) column and a column for each field. People with no contact are counted as missing; save them first with contact-import. Then announce --field reaches them by value.

- `--to <string>` Phone numbers or email addresses, comma-separated, with --field.
- `--field <string>` A custom field, as name=value, for everybody in --to. Repeat it for more; name= with nothing after it removes one.
- `--file <string>` Or a CSV with a header row: a phone (or handle) column, and each other column a field. An empty cell leaves that field as it is.

### mb people

A project's people, to analyse and make lists from: who was texted and who never was, by which automations, announcements and scheduled messages, who wrote back, their line type and carrier, tags. A page (up to 1,000) or --all; --out writes a CSV. Filters combine.

- `--handles <string>` These people only: numbers or emails, comma-separated (1,000 at most).
- `--texted <string>` true: texted at least once (a text that reached them); false: never.
- `--never-texted` Only people never texted (as --texted false).
- `--texted-since <string>` Last texted at or after: RFC 3339, or 7d, 12h, 30m ago.
- `--not-texted-since <string>` Not texted since (last texted before it, or never): RFC 3339, or 7d, 12h, 30m.
- `--replied <string>` true: ever wrote to the project; false: never.
- `--replied-since <string>` Last wrote at or after: RFC 3339, or 7d, 12h, 30m ago.
- `--got <string>` Got any of these, comma-separated: automation:<id>, announcement:<id>, scheduled:<id>, or a kind alone (automation, announcement, scheduled, api, console, mac).
- `--not-got <string>` Got none of these (as --got).
- `--tag <string>` Carries any of these tags, comma-separated.
- `--not-tag <string>` Carries none of these tags.
- `--list <string>` On any of these lists, by id or name.
- `--not-list <string>` On none of these lists.
- `--opted-out <string>` true or false.
- `--line-type <string>` mobile, landline, voip or toll_free, comma-separated (from number checks).
- `--carrier <string>` The carrier contains this, like t-mobile.
- `--looked-up <string>` false: never number-checked.
- `--contact <string>` true: in the address book; false: not.
- `--search <string>` The number or name contains this.
- `--campaigns` Each person's campaigns too (what got them, with names).
- `--limit <number>` 1 to 1000 a page; 500 by default.
- `--cursor <string>` The next_cursor of the page before.
- `--all` Every page, followed to the end.
- `--out <string>` Write every row to this CSV file and print how many.

### mb conversion

Report a purchase, so the text that won it is credited: the last text the project sent the buyer within the window (7 days). Once per order_id; sending it again changes nothing. stop_runs takes the buyer out of the project's automations; tag tags them.

- `--handle <string>` Required. The buyer's phone number or email.
- `--order-id <string>` Required. Your id for the order.
- `--amount <string>` Required. What it came to, like 747.00.
- `--currency <string>` Three letters; usd when left out.
- `--at <string>` When it happened, with its offset (2026-11-30T14:05:00Z); now when left out.
- `--window-days <number>` How many days back a text can be credited, 1 to 30; 7.
- `--stop-runs` Take the buyer out of the project's automations, calling off what they had queued.
- `--tag <string>` Tag the buyer (starts the automations that listen for it).

### mb conversions

The purchases reported, newest first, each with the text it is credited to.

- `--from <string>` From this time or date.
- `--to <string>` Before this time or date.
- `--source <string>` Only these: automation:<id>, announcement:<id>, automation, api, console, none (not credited).
- `--handle <string>` One buyer's.
- `--limit <number>` How many, 1 to 500; 100.
- `--cursor <string>` The next_cursor of the page before.

### mb conversions-summary

What texts sold: purchases and revenue, how much of it credited to a text, and by automation, announcement or kind of send, most revenue first.

- `--from <string>` From this time or date.
- `--to <string>` Before this time or date.

### mb people-summary

How many of a project's people match the filters (as people takes them): texted, never texted, replied, opted out, contacts, mobile/landline/VoIP, and the top carriers.

- `--handles <string>` These people only: numbers or emails, comma-separated (1,000 at most).
- `--texted <string>` true: texted at least once (a text that reached them); false: never.
- `--never-texted` Only people never texted (as --texted false).
- `--texted-since <string>` Last texted at or after: RFC 3339, or 7d, 12h, 30m ago.
- `--not-texted-since <string>` Not texted since (last texted before it, or never): RFC 3339, or 7d, 12h, 30m.
- `--replied <string>` true: ever wrote to the project; false: never.
- `--replied-since <string>` Last wrote at or after: RFC 3339, or 7d, 12h, 30m ago.
- `--got <string>` Got any of these, comma-separated: automation:<id>, announcement:<id>, scheduled:<id>, or a kind alone (automation, announcement, scheduled, api, console, mac).
- `--not-got <string>` Got none of these (as --got).
- `--tag <string>` Carries any of these tags, comma-separated.
- `--not-tag <string>` Carries none of these tags.
- `--list <string>` On any of these lists, by id or name.
- `--not-list <string>` On none of these lists.
- `--opted-out <string>` true or false.
- `--line-type <string>` mobile, landline, voip or toll_free, comma-separated (from number checks).
- `--carrier <string>` The carrier contains this, like t-mobile.
- `--looked-up <string>` false: never number-checked.
- `--contact <string>` true: in the address book; false: not.
- `--search <string>` The number or name contains this.

### mb person

One of a project's people by number or email: texts, replies, when, line type, carrier, tags, opt-out, and every campaign that got them.

- `--handle <string>` Required. Their number or email, in any form.

### mb people-campaigns

Every automation, announcement and scheduled send of the project: how many people each reached, failed, and how many wrote back after it.

### mb people-to-list

Put everybody matching the filters (as people takes them) on a list, made by name if new. If an automation starts on the list it messages each new person, so that needs --confirm after the user says yes.

- `--to-list <string>` Required. The list: id or name (made if there is none).
- `--handles <string>` These people only: numbers or emails, comma-separated (1,000 at most).
- `--texted <string>` true: texted at least once (a text that reached them); false: never.
- `--never-texted` Only people never texted (as --texted false).
- `--texted-since <string>` Last texted at or after: RFC 3339, or 7d, 12h, 30m ago.
- `--not-texted-since <string>` Not texted since (last texted before it, or never): RFC 3339, or 7d, 12h, 30m.
- `--replied <string>` true: ever wrote to the project; false: never.
- `--replied-since <string>` Last wrote at or after: RFC 3339, or 7d, 12h, 30m ago.
- `--got <string>` Got any of these, comma-separated: automation:<id>, announcement:<id>, scheduled:<id>, or a kind alone (automation, announcement, scheduled, api, console, mac).
- `--not-got <string>` Got none of these (as --got).
- `--tag <string>` Carries any of these tags, comma-separated.
- `--not-tag <string>` Carries none of these tags.
- `--list <string>` On any of these lists, by id or name.
- `--not-list <string>` On none of these lists.
- `--opted-out <string>` true or false.
- `--line-type <string>` mobile, landline, voip or toll_free, comma-separated (from number checks).
- `--carrier <string>` The carrier contains this, like t-mobile.
- `--looked-up <string>` false: never number-checked.
- `--contact <string>` true: in the address book; false: not.
- `--search <string>` The number or name contains this.
- `--confirm` Add them although an automation on the list will message them.

### mb lookup

Whether iMessage is known to reach a handle. Answered from your own traffic, not from Apple.

- `--handle <string>` Required. Phone number or Apple ID email.

### mb typing

Show or hide the typing bubble in a conversation.

- `--chat-id <string>` Required. The conversation.
- `--off` Hide it rather than show it.

### mb read

Tell the customer their message was seen. Only when a human has looked.

- `--chat-id <string>` Required. The conversation.
- `--unread` Mark unread again.

### mb react

Add or remove a tapback on a message.

- `--id <string>` Required. The message id.
- `--reaction <string>` heart, like, dislike, laugh, emphasize, question. Defaults to heart.
- `--remove` Take it back.

### mb unsend

Unsend a message, inside Apple's two-minute window.

- `--id <string>` Required. The message id.

### mb edit

Change what a sent message says, inside Apple's fifteen-minute window; or, for one still waiting in the queue (held for a limit or the T-Mobile cap, say), the words it goes with.

- `--id <string>` Required. The message id.
- `--text <string>` Required. The replacement text. An empty edit is not an unsend, and is refused.

### mb label

Name a number, so threads say which line they arrived on.

- `--id <string>` Required. The number id.
- `--label <string>` Empty clears it back to the bare handle.

### mb contacts

Names this project has given handles. Shared by everyone on it.

### mb name

Name a handle, or rename one. contact-add does the same and says what it queued for Apple Contacts.

- `--handle <string>` Required. Phone number or Apple ID email.
- `--name <string>` Required. What to call them.

### mb contact-add

Add a contact, or rename one, and queue them for Apple Contacts on this project's numbers, so Messages shows their name. Prints what was queued and how to check. --field sets their custom fields for messages to use.

- `--handle <string>` Required. Phone number or Apple ID email.
- `--name <string>` Their full name. Or give --first-name and --last-name.
- `--first-name <string>` Their first name.
- `--last-name <string>` Their last name.
- `--field <string>` A custom field, as name=value. Repeat it for more: --field product=Hoodie --field amount=$48. Sets those fields and keeps the others; name= with nothing or only spaces after it removes one. Messages read them as {{ contact.custom.product }}.
- `--no-sync` Save them in Miss Blue only, not in Apple Contacts.

### mb contact

One contact, and whether Apple Contacts on each of this project's numbers has them yet: queued, synced or failed.

- `--handle <string>` Required. Phone number or Apple ID email.

### mb contact-sync

Put a saved contact in Apple Contacts again, on each of this project's numbers or one of them, and wait for each to answer. For a number that did not take it.

- `--handle <string>` Required. Phone number or Apple ID email.
- `--from <string>` Only this number id. Every number of this project by default.

### mb forget

Remove a name from the project's book.

- `--id <string>` Required. The contact id, from `contacts`.

### mb opt-outs

Everybody this project will not message, and how each asked: a reply Miss Blue understood (keyword) or one added by hand or by key (staff).

### mb opt-out

Stop messaging somebody who asked not to be messaged, however they asked. Anything already queued to them is cancelled, and every later send to them is refused. Do this whenever somebody asks you to stop, in any words.

- `--handle <string>` Required. Phone number or email address. No saved contact needed.
- `--note <string>` How they asked, for whoever reads the list later.

### mb opt-out-remove

Message somebody again after they opted out, because they asked to start again: confirm with the person you work for first. Needs a key made by an owner or admin of the organization.

- `--handle <string>` Required. Phone number or email address.
- `--note <string>` Required. How they asked to start again, for example "texted START on 9/27".

### mb block

Block a phone number or email across the whole organization, saved as a contact or not: nothing is sent to them from any number, and anything queued is cancelled.

- `--handle <string>` Required. Phone number or Apple ID email.

### mb unblock

Lift a block, so the organization may message this person again. Confirm with the person you work for first. Needs a key made by an owner or admin of the organization.

- `--handle <string>` Required. Phone number or Apple ID email.

### mb cancel

Cancel a message that has not gone yet: queued, held for review, or waiting for its number to come back.

- `--id <string>` Required. The message id.

### mb resend

Send a held or failed message again, as it was. Confirm with the person you work for first.

- `--id <string>` Required. The message id.

### mb resolve

Mark a conversation done. It opens again by itself when they write back.

- `--chat-id <string>` Required. The conversation, from `threads`.
- `--handle <string>` Who the conversation is with. Read from a one-to-one chat_id when left out.

### mb reopen

Open a conversation that was marked done.

- `--chat-id <string>` Required. The conversation, from `threads`.
- `--handle <string>` Who the conversation is with. Read from a one-to-one chat_id when left out.

### mb notes

The team's internal notes on a conversation. The customer never sees them.

- `--chat-id <string>` Required. The conversation, from `threads`.

### mb note

Leave an internal note on a conversation for the team. The customer never sees it.

- `--chat-id <string>` Required. The conversation, from `threads`.
- `--text <string>` Required. The note.
- `--handle <string>` Who the conversation is with. Read from a one-to-one chat_id when left out.

### mb note-rm

Remove an internal note. Only one this key, or you, wrote.

- `--id <string>` Required. The note id, from `notes`.

### mb group-create

Start a group iMessage with two or more people and send its first message. Confirm with the person you work for first.

- `--to <string>` Required. Two or more phone numbers or Apple ID emails, comma separated.
- `--text <string>` Required. The first message.
- `--from <string>` Which of this project's numbers. The only one by default.

### mb group

One group conversation: its name and who is in it.

- `--chat-id <string>` Required. The conversation, from `threads`.

### mb group-rename

Name a group conversation, as everybody in it sees it. Confirm with the person you work for first.

- `--chat-id <string>` Required. The conversation, from `threads`.
- `--name <string>` Required. The new name.

### mb group-add

Add somebody to a group conversation; everybody in it sees them join. Confirm with the person you work for first.

- `--chat-id <string>` Required. The conversation, from `threads`.
- `--handle <string>` Required. Phone number or Apple ID email.

### mb group-remove

Take somebody out of a group conversation; everybody in it sees them leave. Confirm with the person you work for first.

- `--chat-id <string>` Required. The conversation, from `threads`.
- `--handle <string>` Required. Phone number or Apple ID email.

### mb templates

The project's saved message templates.

### mb template-add

Save a message template. It can use {{ variables }}: see `template-variables`.

- `--name <string>` Required. What to call it.
- `--text <string>` Required. The message.

### mb template-update

Change a saved template's name and text.

- `--id <string>` Required. The template id, from `templates`.
- `--name <string>` Required. What to call it.
- `--text <string>` Required. The message.

### mb template-rm

Delete a saved template.

- `--id <string>` Required. The template id, from `templates`.

### mb template-preview

Show how a message with {{ variables }} reads for one contact, or for somebody with no details.

- `--text <string>` Required. The message.
- `--handle <string>` A saved contact to fill it in for.

### mb test-send

Send every version of an announcement or an automation's step, or a text, to one test phone, filled in for a saved contact: what each person will get, read on your own phone before a launch. Each goes as one of your own sends (opt-outs, blocks and the number's pace apply); a second copy of one still on its way waits for the first to land.

- `--to <string>` Required. The test phone every version goes to.
- `--as <string>` The saved contact whose details fill in {{ variables }}; the test phone itself when left out.
- `--announcement <string>` An announcement's id: its versions, or its one text.
- `--automation <string>` An automation's id: a step's versions, or its one text.
- `--step <number>` With --automation: the step, by its number in the flow from 1; the first that sends a message when left out.
- `--text <string>` Or one text to send as written, variables filled in.
- `--number <string>` The number to send from; the announcement's or automation's own when left out.
- `--label` Begin each with its letter ("A: ") so ten in a row are told apart.

### mb template-variables

The {{ variables }} a message can use in this project, custom fields included.

### mb project

This project: its numbers, its settings, and your role in it.

### mb project-rename

Rename this project. Needs a key made by an owner or admin.

- `--name <string>` Required. The new name.

### mb setting

Change one project setting: opt-out-detection on or off, auto-typing on or off, one-automation-at-a-time on or off (nobody is started on a list or tag automation while partway through another), links-need-reply on or off (a text with a link is refused to anybody who has never written to this project), waiting-alert in minutes or off (tell the project's webhooks, as conversation.waiting, about somebody who has waited that long for a reply), or sender-routing single or round-robin. Turning opt-out detection off, and sender routing, need a key made by an owner or admin.

- `--name <string>` Required. opt-out-detection, auto-typing, one-automation-at-a-time, links-need-reply, waiting-alert or sender-routing.
- `--value <string>` Required. on or off; single or round-robin for sender-routing; minutes (5 to 1440) or off for waiting-alert.

### mb link-tagging

How this project's links are tagged with where they came from (UTM), so its site can tell which text, announcement or flow step sent a visitor. With no flags it shows the setting. Only links to the project's own --domains are tagged; a parameter a link already has is kept; nothing personal goes in the address. Changing it needs a key made by an owner or admin.

- `--on` Tag links. The first time, give --domains as well.
- `--off` Stop tagging links. The rest of the setting is kept.
- `--domains <string>` Your own domains, comma-separated, replacing the list: coreagerx.com,superhealthyrx.com. Each covers its subdomains.
- `--source <string>` utm_source. sms unless you say otherwise.
- `--medium <string>` utm_medium. text unless you say otherwise.
- `--click-id <string>` on or off: add mb_mid=<message id> to each link, to join a visit to the exact message. Off by default.
- `--params <string>` More parameters, name=value comma-separated, replacing the ones set before: ref=missblue. `none` clears them.

### mb sending-stats

Each of this project's numbers: sent and received today, how many new people it has messaged of its daily limit, how many first messages are waiting, and when it can message the next new person (next_new_contact_at). An iMessage number's queue too: how many wait, how many are held and till when, when the last goes (clears_at), and whether its Mac can send now.

### mb carrier-limits

What T-Mobile's daily cap and the organization's own T-Mobile allowance are doing to this project's Twilio lines: texts to T-Mobile today (our count, a guide), whether the cap was reached and until when, the automated allowance used, how many texts are held and until when, and each line's queue with the soonest it could clear.

### mb traffic

Messages in and out over time, per day.

- `--days <number>` How far back to count. 1 to 90, 30 by default.

### mb report

The project's outreach report: reach, replies and response times.

- `--days <number>` How far back to count. 1 to 90, 30 by default.

### mb webhook-on

Turn a webhook endpoint back on.

- `--id <string>` Required. The endpoint id, from `webhooks`.

### mb webhook-off

Pause a webhook endpoint without deleting it.

- `--id <string>` Required. The endpoint id, from `webhooks`.

### mb list-rename

Rename a list, or change its description.

- `--list <string>` Required. The list's name or id, from `lists`.
- `--name <string>` Required. The new name.
- `--description <string>` What the list is for.

### mb list-delete

Delete a list. The contacts on it are kept.

- `--list <string>` Required. The list's name or id, from `lists`.

### mb audience

Which lists and tags one person is on in this project.

- `--handle <string>` Required. Phone number or Apple ID email.

### mb number

One of this project's numbers: its handle, label and whether it is on iMessage now.

- `--from <string>` Which of this project's numbers. The only one by default.

### mb number-profile

Set the name people see for a number in iMessage. Everybody it messages sees the change: confirm with the person you work for first.

- `--from <string>` Which of this project's numbers. The only one by default.
- `--first-name <string>` Required. First name.
- `--last-name <string>` Last name.

### mb call-forwarding

Where calls to a number are forwarded, if anywhere.

- `--from <string>` Which of this project's numbers. The only one by default.

### mb call-forward

Ask for calls to a number to be forwarded to another phone. It is a request staff carry out, and a number gets two a month: confirm with the person you work for first.

- `--from <string>` Which of this project's numbers. The only one by default.
- `--to <string>` Required. The phone number to forward to.

### mb unread

How many conversations have messages you have not read. Needs a signed-in person (mb login): a key reads nothing, so it always sees 0.

### mb location-request

Ask somebody to share their location in Find My. Confirm with the person you work for first.

- `--chat-id <string>` Required. The conversation, from `threads`.
- `--to <string>` Required. Their phone number or Apple ID email.

### mb location

Somebody's shared location, when they have shared it.

- `--chat-id <string>` Required. The conversation, from `threads`.
- `--to <string>` Required. Their phone number or Apple ID email.

### mb sync

Read a number's conversations from its Mac again, to fill in anything missed.

- `--from <string>` Which of this project's numbers. The only one by default.

### mb webhooks

The endpoints this project sends events to.

### mb webhook-add

Register where events should go.

- `--url <string>` Required. https, and not a private address.

### mb webhook-rm

Stop sending to an endpoint.

- `--id <string>` Required. The endpoint id.

### mb deliveries

What we tried to send an endpoint, and what came back.

- `--id <string>` Required. The endpoint id.

### mb announcements

Announcements (blasts) in this project, with how each is going.

### mb announce

Draft an announcement (one message to many people) and preview it. Sends nothing. Show the user the preview (how many people, how many are first contacts and how long their pacing takes, who is left out) and the exact text before `announce-send`.

- `--text <string>` Required. The message. Everybody gets the same words.
- `--to <string>` Phone numbers or emails, separated by commas.
- `--list <string>` List ids or names, separated by commas. Everybody on them now.
- `--tag <string>` Tags, separated by commas. Everybody carrying them now.
- `--field <string>` Everybody whose contact has this custom field value now, exactly (case counts), as name=value. Repeat it for more, and all must match: --field plan=gold --field lead_source=fair. Added to --to, --list and --tag, not narrowing them.
- `--from <string>` Number id to send from; `auto` for every number of the project, each person from the one the project's routing gives them (as an automation on Auto); or several ids separated by commas, Auto among only those. Defaults to your only number.
- `--title <string>` An internal name. Nobody receiving it sees this.
- `--at <string>` When to start, with a UTC offset: 2026-10-02T09:00:00-05:00. Otherwise when sent.
- `--time-zone <string>` The zone --at was chosen in, like America/Chicago. Shown in the console.
- `--reply-window-hours <number>` How long a reply still counts as a reply to it. 1 to 720, 72 by default.
- `--skip-texted-hours <number>` Leave out anybody this project texted in the last this many hours (1 to 720), or has a text on its way to, as each comes to be sent: they are skipped, saying why. Off unless given.
- `--exclude-tags <string>` Leave out anybody carrying one of these tags (up to 20, separated by commas): skipped when it is drafted, saying which tag, and again as each comes to be sent, so somebody tagged later is left out too. For people who complained, asked for a refund, or already have a plan.
- `--text-b <string>` An A/B test: version B of the message. --text is version A. Each person gets one.
- `--text-c <string>` Version C, with --text-b, for an A/B test.
- `--versions <string>` Versions B onward, for a test of up to ten (A to J) with --text as A: a JSON list of texts, like '["B", "C", "D"]'. Instead of --text-b/--text-c.
- `--weights <string>` Each version's share of the list, in percent, A first: 50,30,20. An even split unless given.
- `--test-first <string>` Send the versions to this share of the list first, like 20%, then the rest the one with the best reply rate. 5% to 50%.
- `--pick-after <string>` With --test-first: how long after the test has gone out to pick, like 4h. 1h to 72h, 4h by default.

### mb announce-send

Send a drafted announcement. Prints the preview again. Only after the user has seen the preview and the text and explicitly said yes: pass confirm. Without it nothing is sent.

- `--id <string>` Required. The announcement id, from `announce` or `announcements`.
- `--confirm` The user said yes to this preview. Without it, nothing is sent.

### mb announce-cancel

Cancel an announcement. One already sending stops; what went out stays out.

- `--id <string>` Required. The announcement id.

### mb scheduled

Messages scheduled for later, and what became of them: latest first, a page of up to 1,000 with `total` and `next_cursor`, --all for every page, or --id for one.

- `--id <string>` One scheduled message, with its status and sent_message_id.
- `--status <string>` Only these, comma-separated: pending, sending, sent, cancelled, failed.
- `--from <string>` Only those due at or after this time (RFC 3339).
- `--to <string>` Only those due before this time (RFC 3339).
- `--recipient <string>` Only those to this phone number or email.
- `--order <string>` `newest` (default) or `soonest`.
- `--limit <number>` 1 to 1000 a page; 500 by default.
- `--cursor <string>` The next_cursor of the page before.
- `--all` Every page, followed to the end, as one list.

### mb schedule

Schedule one message for later. Pick a time that suits the recipient where they are.

- `--to <string>` Required. Phone number or Apple ID email.
- `--text <string>` Required. The message.
- `--at <string>` Required. When, with the recipient's UTC offset: 2026-10-02T09:00:00-05:00.
- `--time-zone <string>` The zone the time was chosen in, like America/Chicago. Shown in the console.
- `--from <string>` Number id to send from. Defaults to your only number.
- `--no-tag-links` Send its links as written, when the project tags links (`mb link-tagging`).

### mb schedule-cancel

Cancel a scheduled message that has not gone yet.

- `--id <string>` Required. The scheduled message id, from `scheduled`.

### mb verify

Hand out a phone verification code. The person texts the six digits to your number (the link types them), which proves they hold that phone. Returns the code, the sms: link, and a hosted page (`url`) to send them to.

- `--phone <string>` Accept the code only from this phone, like +15551234567.
- `--reference <string>` Your own id for it (a user, a signup), handed back untouched.
- `--business-name <string>` What the page and the reply call you. Defaults to your organization's name.
- `--return-url <string>` An https address the hosted page sends them to once verified.
- `--expires-in <number>` Seconds the code lasts, 60 to 3600. Default 600.
- `--reply-text <string>` What your number answers once they are verified, instead of the default.
- `--no-reply` Send no answer once they are verified.
- `--from <string>` Number id the code is texted to. Defaults to the project's only number that can take codes.

### mb verification

One phone verification: pending, verified, expired or cancelled, and the phone it came from.

- `--id <string>` Required. The verification id, from `verify`.

### mb verifications

This project's latest phone verifications, and its numbers that can take codes.

### mb verify-cancel

Withdraw a phone verification code that has not been used.

- `--id <string>` Required. The verification id, from `verify`.

### mb text-us-button

The script tag for a Text us chat button on a website, so visitors text your number first: Messages on a phone, a QR code on a computer. Prints the snippet to paste before </body>; nothing is sent.

- `--name <string>` Who they are texting, shown in the panel: your business's name.
- `--message <string>` The first line typed for them. Default: Hi! I have a question.
- `--label <string>` The button's words. Default: Text us.
- `--color <string>` The button's colour, #rrggbb.
- `--from <string>` Number id to text. Defaults to your only number.

### mb automations

Automations in this project: what starts each, its steps, and whether it is on.

### mb automation

One automation, and what switching it on would do: who it reaches now and how long first contacts take.

- `--id <string>` Required. The automation id, from `automations`.

### mb automation-create

Create an automation, switched off. A keyword reply, or a message when somebody joins a list or gets a tag, then a wait, then a follow-up only if they did not reply. A list or tag automation sends from Auto unless given a number. --hours keeps it to business hours. Only for people who asked to hear from this business.

- `--name <string>` What to call it. Required unless --file has one.
- `--file <string>` A JSON file with the whole automation, as the API takes it. Other flags are ignored.
- `--keyword <string>` Reply when somebody texts one of these words. Separated by commas.
- `--list <string>` Start when somebody joins this list. Id or name.
- `--tag <string>` Start when somebody gets this tag.
- `--trigger <string>` Or `first_message` (somebody new writes) or `conversation_opened` (any message).
- `--text <string>` The first message it sends. Required unless --file.
- `--wait <string>` How long before the follow-up: 30m, 36h, 2d. Up to 31 days.
- `--follow-up <string>` A second message after --wait. By default only if they have not replied since the first.
- `--follow-up-if <string>` When the follow-up goes: `not_replied_since_last` (the default), `not_replied` (since it started), `replied_since_last` or `replied`.
- `--follow-up-anyway` Send the follow-up whether or not they replied.
- `--text-b <string>` An A/B test: version B of the first message. --text is version A. Each person gets one version, and keeps it for the follow-up.
- `--text-c <string>` Version C of the first message, with --text-b.
- `--versions <string>` Versions B onward, for a test of up to ten (A to J) with --text as A: a JSON list of texts, like '["B", "C", "D"]'. Instead of --text-b/--text-c.
- `--weights <string>` Each version's share of new people, in percent, A first: 50,30,20. Also the follow-up's when it has as many versions. An even split unless given.
- `--follow-up-b <string>` Version B of the follow-up. People on B hear it; anybody on C hears A where there is no C.
- `--follow-up-c <string>` Version C of the follow-up, with --follow-up-b.
- `--follow-up-versions <string>` Versions B onward of the follow-up, as --versions is for the first message.
- `--from <string>` Number id it sends from. A list or tag automation without one sends from Auto: each person gets the best of this project's numbers.
- `--stop-on-reply` End a person's run as soon as they reply. On unless you pass --stop-on-reply false.
- `--allow-repeat` Let the same person go through it more than once.
- `--skip-recent-days <string>` A list or tag automation leaves out anybody who wrote to this project in the last this many days (1 to 365), since they are already talking to you. `off` turns it off. 7 on a new list or tag automation unless given, except with --file, which is saved as written.
- `--skip-texted-hours <string>` A list or tag automation leaves out anybody this project texted in the last this many hours (1 to 720), or has a text on its way to, so a second campaign does not text them again the same day. `off` turns it off. Off unless given.
- `--first-per-day <string>` At most this many people a day (1 to 100000) get its first message; the rest wait for the next day, in the order they joined. Follow-ups to people already in it are never held. A day in its sending hours' time zone, or Pacific without. `off` turns it off. Off unless given.
- `--exit-tags <string>` Tags that keep people out, separated by commas, like paid,booked. It does not start for anybody with one, and anybody in it leaves when one is added, with what it had waiting called off. `none` clears them.
- `--on-finish-tag <string>` Tag people when their run of this automation ends, like finished, so an automation started by that tag picks them up. Only runs that end from now on are tagged. `none` turns it off.
- `--on-finish-if <string>` Whose ends get --on-finish-tag: never_replied (nothing came in from them during the run, or in the day after it ended, so they are tagged a day after they finish; the default), replied, or any.
- `--hours <string>` Only send between these times, like 08:00-18:00 or 9am-5pm. A message due outside them waits until they open; what starts it still starts it at any time.
- `--time-zone <string>` The zone --hours are in, like America/Chicago. Eastern (America/New_York) unless given.
- `--days <string>` The days it sends on, with --hours: mon-fri, mon,wed,fri or weekends. Every day unless given.
- `--any-time` Send at any hour, with no --hours. The default.

### mb automation-update

Change an automation. Pass only what changes: --name, --from, --stop-on-reply, --allow-repeat, --skip-recent-days, --skip-texted-hours, --exit-tags, --on-finish-tag, --on-finish-if, --reply-rules or the hours flags alone keep its trigger and steps; a trigger flag replaces the trigger; --text and the follow-up flags replace the steps; --file replaces the whole thing. People partway through keep their step number.

- `--id <string>` Required. The automation id.
- `--file <string>` A JSON file with the whole automation, as the API takes it.
- `--name <string>` A new name.
- `--keyword <string>` Reply when somebody texts one of these words. Separated by commas.
- `--list <string>` Start when somebody joins this list. Id or name.
- `--tag <string>` Start when somebody gets this tag.
- `--trigger <string>` Or `first_message` (somebody new writes) or `conversation_opened` (any message).
- `--text <string>` A new first message. Replaces the steps, with the follow-up flags.
- `--wait <string>` How long before the follow-up: 30m, 36h, 2d. Up to 31 days.
- `--follow-up <string>` A second message after --wait. By default only if they have not replied since the first.
- `--follow-up-if <string>` When the follow-up goes: `not_replied_since_last` (the default), `not_replied` (since it started), `replied_since_last` or `replied`.
- `--follow-up-anyway` Send the follow-up whether or not they replied.
- `--text-b <string>` An A/B test: version B of the first message, with --text as A. Replaces the steps.
- `--text-c <string>` Version C of the first message, with --text-b.
- `--versions <string>` Versions B onward, for a test of up to ten (A to J) with --text as A: a JSON list of texts, like '["B", "C", "D"]'. Instead of --text-b/--text-c.
- `--weights <string>` Each version's share of new people, A first: 50,30,20. To change only the weights, use `variant-weights`.
- `--follow-up-b <string>` Version B of the follow-up.
- `--follow-up-c <string>` Version C of the follow-up, with --follow-up-b.
- `--follow-up-versions <string>` Versions B onward of the follow-up, as --versions is for the first message.
- `--from <string>` Number id it sends from, or `auto` for Auto.
- `--stop-on-reply` End a person's run as soon as they reply: true or false. Absent keeps what it has.
- `--allow-repeat` Let the same person go through it more than once.
- `--skip-recent-days <string>` A list or tag automation leaves out anybody who wrote to this project in the last this many days (1 to 365), since they are already talking to you. `off` turns it off. 7 on a new list or tag automation unless given, except with --file, which is saved as written.
- `--skip-texted-hours <string>` A list or tag automation leaves out anybody this project texted in the last this many hours (1 to 720), or has a text on its way to, so a second campaign does not text them again the same day. `off` turns it off. Off unless given.
- `--first-per-day <string>` At most this many people a day (1 to 100000) get its first message; the rest wait for the next day, in the order they joined. Follow-ups to people already in it are never held. A day in its sending hours' time zone, or Pacific without. `off` turns it off. Off unless given.
- `--exit-tags <string>` Tags that keep people out, separated by commas, like paid,booked. It does not start for anybody with one, and anybody in it leaves when one is added, with what it had waiting called off. `none` clears them.
- `--on-finish-tag <string>` Tag people when their run of this automation ends, like finished, so an automation started by that tag picks them up. Only runs that end from now on are tagged. `none` turns it off.
- `--reply-rules <string>` What it answers at once when somebody it texted writes back: a JSON array of rules, @file.json, or none. Each rule is {"name": "yes", "when": "yes" | "no" | "any_of", "words": [...] (any_of), "after_step": 1 (optional), "reply": "text"}. A stop never matches; each rule answers a person once.
- `--on-finish-if <string>` Whose ends get --on-finish-tag: never_replied (nothing came in from them during the run, or in the day after it ended, so they are tagged a day after they finish; the default), replied, or any.
- `--hours <string>` Only send between these times, like 08:00-18:00 or 9am-5pm. Keeps its zone and days unless you change them.
- `--time-zone <string>` The zone its hours are in, like America/Chicago. Eastern (America/New_York) for new hours unless given.
- `--days <string>` The days it sends on: mon-fri, mon,wed,fri or weekends. Needs hours, given now or already set.
- `--any-time` Clear its hours: send at any time again.

### mb automation-on

Switch an automation on. Show the user what it will send and who it reaches first. With include_existing it also messages everybody already on the list or tag, which needs confirm after the user says yes.

- `--id <string>` Required. The automation id.
- `--include-existing` Also start it for everybody already on the list or carrying the tag.
- `--confirm` The user said yes to messaging everybody already there.

### mb automation-off

Switch an automation off. Everybody partway through it stops. Texts they already had queued still go unless call_off_queued.

- `--id <string>` Required. The automation id.
- `--call-off-queued` Also call off the texts its runs had already queued.

### mb automation-schedule

Set when an automation switches itself on and off, for a sale or offer with a deadline. At its end it stops everybody partway through and calls off their queued texts, so nothing goes after it. With include_existing its start also messages everybody already on the list or tag, which needs confirm after the user says yes.

- `--id <string>` Required. The automation id.
- `--starts-at <string>` When it switches on: a time with its offset, like 2026-12-01T09:00:00-05:00. none clears it. Left out: kept as it is.
- `--ends-at <string>` When it switches off: a time with its offset, like 2026-12-01T23:59:00-05:00. none clears it. Left out: kept as it is.
- `--include-existing` At its start, also start it for everybody already on the list or carrying the tag.
- `--confirm` The user said yes to messaging everybody already there at its start.
- `--clear` Clear both times.

### mb automation-delete

Delete an automation and everything partway through it. Ask the user first.

- `--id <string>` Required. The automation id.

### mb automation-runs

Who is in an automation and how far they got, or which automations are messaging one person.

- `--id <string>` The automation id. Required unless --handle.
- `--status <string>` Only `running`, `done`, `stopped` or `failed`.
- `--outcome <string>` Only runs that ended this way: `completed`, `replied`, `stopped`, `number_left`, `gave_up` or `failed`.
- `--handle <string>` Instead: what is running for this person right now, across automations.
- `--limit <number>` How many to show. 1 to 500, 100 by default.
- `--offset <number>` How many to skip, for the next page.

### mb automation-status

One person and this project's automations: which they are in, how the last ones ended and why, whether they are free to start one, and for each automation whether it would start for them now or what stops it.

- `--handle <string>` Required. Their phone number or email.

### mb automation-stats

How an automation is doing, step by step: sent, delivered, read (opened), replied and opted out, with reply and opt-out rates, and how people's runs ended. Read only counts people with read receipts on, so it is at least that many.

- `--id <string>` Required. The automation id, from `automations`.
- `--days <number>` Count messages sent in the last this many days. 1 to 365, 30 by default.
- `--all` Count everything since the automation began, instead of --days.
- `--variant <string>` Only this version of each step's text, for A/B/C tests.

### mb variant-use

"Use this one" in an A/B/C test. For an automation, one step's version for everybody who reaches that step from now on (weights 100/0/0), including people given another version earlier; the others' results stay. For an announcement, everybody not yet sent gets it, which ends a test first's wait. Ask the user first.

- `--automation <string>` The automation id. Or --announcement.
- `--step <number>` With --automation: the step's number, from 1, as `automation-stats` numbers it.
- `--announcement <string>` The announcement id, instead of --automation.
- `--letter <string>` Required. The version: a letter from A to J.

### mb variant-weights

Change the weights of an automation's A/B/C test, on the first step with versions (later steps follow its split). They decide the version of people who reach it from now on; anybody already given a version keeps it.

- `--automation <string>` Required. The automation id.
- `--step <number>` Required. The step's number, from 1, as `automation-stats` numbers it.
- `--weights <string>` Required. Each version's share in percent, A first, adding up to 100: 70,30 or 50,30,20.

### mb automation-replies

Which texts got the replies: who answered an automation, what they said and when, the message they answered, and a link to the conversation. Newest first.

- `--id <string>` Required. The automation id, from `automations`.
- `--step <number>` Only replies to this step's messages: its number, from 1, as `automation-stats` numbers it.
- `--days <number>` Only replies to messages sent in the last this many days. All of them by default.
- `--variant <string>` Only replies to this version of the text, for A/B/C tests.
- `--limit <number>` How many to show. 1 to 100, 25 by default.
- `--cursor <string>` `next_cursor` from the page before, for the next page.

### mb automation-enroll

Start an automation for people now, whatever its trigger, and say for each whether it started or why not (already in it, an exit tag, wrote in recently, in another automation). --dry-run says the same and starts nobody.

- `--id <string>` Required. The automation id.
- `--handle <string>` One person's phone number or email.
- `--handles <string>` Several, separated by commas.
- `--file <string>` A CSV or text file of numbers (the phone column, or the first).
- `--dry-run` Say who would start and why not, starting nobody.

### mb automation-stop

Take people out of automations: one person from one (--id --handle), or a list from every automation they are in (--handles or --file, and --id to narrow), calling off what each had waiting. Everybody else carries on.

- `--id <string>` The automation id, or several separated by commas (not --id repeated). Absent: every automation of the project.
- `--handle <string>` One person's phone number or email.
- `--handles <string>` Several, separated by commas.
- `--file <string>` A CSV or text file of numbers (the phone column, or the first).
- `--reason <string>` Why, as each run will say. Default: removed from its flows by hand.

### mb lists

Lists in this project, and how many people are on each.

### mb list-create

Make a list.

- `--name <string>` Required. Unique in this project.
- `--description <string>` What it is for.

### mb list-members

Who is on a list, newest first: a page of up to 1,000 with `total` and `next_cursor`, or with --all every member.

- `--list <string>` Required. List id or name.
- `--limit <number>` 1 to 1000 a page; 500 by default.
- `--cursor <string>` The next_cursor of the page before.
- `--all` Every page, followed to the end, as one list.

### mb tag-people

Who carries a tag, newest first: a page of up to 1,000 with `total` and `next_cursor`, or with --all everybody.

- `--tag <string>` Required. The tag.
- `--limit <number>` 1 to 1000 a page; 500 by default.
- `--cursor <string>` The next_cursor of the page before.
- `--all` Every page, followed to the end, as one list.

### mb list-add

Add people to a list. If an automation starts on this list, each new person is messaged, so that needs confirm after the user says yes.

- `--list <string>` Required. List id or name.
- `--handles <string>` Required. Phone numbers or emails, separated by commas.
- `--confirm` The user said yes to the automation messaging them.

### mb list-remove

Take somebody off a list. An automation they are in carries on.

- `--list <string>` Required. List id or name.
- `--handle <string>` Required. Their phone number or email.

### mb tags

Tags in this project, and how many people carry each.

### mb tag

Tag people. If an automation starts on this tag, each newly tagged person is messaged, so that needs confirm after the user says yes.

- `--tag <string>` Required. The tag. Case and extra spaces do not matter.
- `--handles <string>` Required. Phone numbers or emails, separated by commas.
- `--confirm` The user said yes to the automation messaging them.

### mb untag

Take a tag off somebody.

- `--tag <string>` Required. The tag.
- `--handle <string>` Required. Their phone number or email.

### mb mcp

Serve every command above as MCP tools over stdio. `--project <id>` pins the project for that agent.

<!-- mb skill 0.2.87 d84566ace3f19be0 -->
