# mb, the Miss Blue command line

`mb` is the [Miss Blue](https://missblue.dev) API from a terminal: send and
read iMessages from your numbers, look people up, manage contacts and webhooks.
`mb mcp` serves the same commands to an AI agent (Claude Code, Codex,
OpenCode, Cursor, Claude Desktop, and anything else that speaks MCP).

This repository holds the official builds. The source is not public.

Current version: **0.2.87**

## Install

**macOS and Linux**

```sh
curl -fsSL https://github.com/danest/missblue-cli/releases/latest/download/install.sh | sh
```

**Windows** (PowerShell)

```powershell
irm https://github.com/danest/missblue-cli/releases/latest/download/install.ps1 | iex
```

The installer picks the build for your machine (macOS Apple Silicon or Intel,
Linux x86_64 or arm64, Windows x86_64), checks it against the release's
`SHA256SUMS`, and installs `mb`. Run it again to update.

Or download the archive for your platform from the
[latest release](https://github.com/danest/missblue-cli/releases/latest) and
put `mb` on your `PATH`.

## Sign in and choose a project

```sh
mb login
```

`mb login` prints a short code and opens the Miss Blue console, where you
approve it. Nothing is pasted. Then it asks which organization and project to
work in, and remembers it.

```sh
mb use                 # choose again
mb use <project-id>    # or set it directly
mb whoami              # who you are, and the current project
```

`--project <id>` on any command, or `MISS_BLUE_PROJECT`, acts on another
project once. For CI and servers, set `MISS_BLUE_API_KEY` to a project key
from the console's Developers page instead of signing in.

## Use with AI agents

Install the Miss Blue skill so your agent knows how to use `mb` and what it
must never do:

```sh
mb skill install            # Claude Code, Cursor and OpenCode (~/.claude/skills)
mb skill install --codex    # Codex, Cursor and OpenCode (~/.agents/skills)
```

The same file is published with every release as
[SKILL.md](https://github.com/danest/missblue-cli/releases/latest/download/SKILL.md)
and kept in this repository at `skills/missblue/SKILL.md`.

`mb mcp` serves every command below as an MCP tool over stdio. For example,
Claude Code:

```sh
claude mcp add missblue -- mb mcp --project <project-id>
```

Setup for Codex, OpenCode, Cursor, Claude Desktop, VS Code and
Gemini CLI: https://missblue.dev/docs/cli

## Commands

```
mb: the Miss Blue API from a terminal

USAGE
  mb <command> [--flag value]

SIGNING IN
  login              Approve this machine in a browser. No key to paste.
                     Then choose the organization and project to work in.
                       --no-browser   print the URL instead of opening one
  use [project]      Choose the project again, from a list or by id or name.
  logout             Forget the saved token on this machine.

AI AGENTS
  skill              Print the Miss Blue skill: how an agent should use mb.
  skill install      Install it for Claude Code (also read by Cursor and OpenCode).
                       --codex   for Codex instead (~/.agents/skills)
                       --repo    into this directory, to commit for a team
                       --force   replace a copy that was edited by hand

  --project <id>     On any command: act on this project instead, once.
  MISS_BLUE_PROJECT  The same, for a whole shell or script.
  MISS_BLUE_API_KEY  A project key instead of a login. Wins over a saved login,
                     and its project is the key's.
  MISS_BLUE_API_URL  Another server; defaults to the hosted API.

COMMANDS
  staff-organizations  Staff: list organizations for administration.
  twilio               Staff: configure an organization’s Twilio connection, project numbers, SMS limits and calling. Connecting a number replaces its incoming webhook; confirm the organization and number first.
                         --organization     Organization UUID; staff login required. (required)
                         --action           status, configure, connect, enable, disable, numbers, import, limits, voice-setup or voice-number. (required)
                         --env-file         Private dotenv file containing TWILIO_ACCOUNT_SID, TWILIO_API_KEY_SID, TWILIO_API_KEY_SECRET and TWILIO_AUTH_TOKEN. Alternative to credentials_file.
                         --credentials-file Local private JSON file with account_sid, api_key_sid, api_key_secret and auth_token. Secrets are never printed. Do not pass secrets as arguments.
                         --voice            Include incoming/outgoing phone calls in connect-all setup.
                         --number           Miss Blue number UUID for limits or voice-number.
                         --phone-sid        Twilio PN SID to import.
                         --project          Project UUID in this organization.
                         --new-contact-limit New people per rolling 24 hours.
                         --daily-message-limit All messages per rolling 24 hours.
                         --interval-ms      Minimum milliseconds between sends.
                         --enabled          Enable voice for the selected number.
  whoami               What this key is, and which project it holds.
  numbers              The numbers this project holds.
  send                 Send an iMessage.
                         --to               Phone number, Apple ID email, or a chat_id. (required)
                         --text             The message. Optional only when sending a file.
                         --from             Number id to send from. Defaults to your only number.
                         --file             A file to send. Uploaded first, then sent.
                         --allow-duplicate  Send although the same text went there moments ago.
                         --manual           Send now like a person typing in the inbox: not held by the line's daily total. Opt-outs, blocks and the new-people limit still apply. Use for one-off human-initiated sends, not bulk.
                         --no-tag-links     Send this one's links as written, when the project tags links (`mb link-tagging`).
                         --author           Who wrote it: ai, automated, or with an API key a project member's email (their name shows on it and the team analytics credit them). me sends it as your own. An AI agent's sends (the MCP server, Claude Code) are ai unless this says otherwise; MISS_BLUE_AUTHOR sets a default.
                         --wait             Wait until it is `sent`, `delivered` or `read`, then print it. Exits with an error if that has not happened in time.
                         --timeout          How long --wait waits: 90s, 5m. A minute by default, at most 10 minutes.
  threads              Conversations, most recent first. With --unreplied, who is waiting on a reply: their latest message came in and needs an answer (not a tapback, an auto-reply or a bare "ok" to a statement, nor somebody blocked, opted out or resolved).
                         --unreplied        Only conversations waiting on a reply.
                         --since            Only conversations active at or after this time (RFC 3339).
                         --before           With --unreplied: only those whose latest message is at or before this time (RFC 3339), so waiting at least that long; or the last page's next_before, to read on.
                         --include          Comma-separated: pending (what they said since our last message, and ours, with what wrote it), contact (saved contact, opt-out standing), last_outbound (our latest text to them on any number), scheduled (a reply already scheduled to them), place (their state and time zones).
                         --search           A number, part of one, a saved name, or words from the conversation.
                         --limit            1 to 500 a page.
  thread               Every message in one conversation.
                         --chat-id          From `threads`. (required)
  messages             Messages across this project's numbers, newest first, with how many match (`total`): narrow by what sent them (an automation, its step and version, an announcement) and by the words they say. A search is counted to 50,000; `total_capped` says there are more.
                         --search           Words the message says, case aside: 3 to 200 characters.
                         --automation       Only what this automation sent (its id).
                         --step             With --automation: one step, by its number in the flow, from 1.
                         --variant          With --automation or --announcement: one version, A to J.
                         --announcement     Only what this announcement sent (its id).
                         --source           What wrote it: automation, announcement, scheduled, api, console, mac, contact_card or reply_rule.
                         --contact          Only messages with this person: their number or address, as sender or recipient.
                         --direction        inbound or outbound.
                         --status           pending, sent, delivered, read, failed or received.
                         --since            From this time (RFC 3339), inclusive.
                         --until            To this time (RFC 3339), inclusive.
                         --limit            1 to 200, default 50.
                         --offset           How many to skip, for the next page.
  feed                 New messages on this project's numbers as they arrive, oldest first, each once: pass the last call's next_cursor as --after, and --wait to hold the call open until something comes. For an integration that reads replies; what happens to a message later (delivered, read) is in its webhooks.
                         --after            Where to start: the last call's next_cursor, or a time (2026-12-01T09:00:00Z). Absent: from now.
                         --wait             Seconds to wait for something new, 0 to 25.
                         --direction        `inbound` or `outbound`.
                         --limit            1 to 200, 100 by default.
  meaning-search       What people texted in, found by what it means rather than its exact words ("not losing weight" finds "the scale hasn't moved"), closest first, on your organization's own OpenAI or OpenRouter key. With --check, an AI model also searches other ways of saying it, then reads the results, as far as they keep matching (up to 1,000), and keeps only those that truly say it, each with why and whether they are still waiting on a reply: seconds, and accurate, for building a list or tag. --tag then tags who it kept (--dry-run says how many first). --per-person keeps each person's closest text.
                         --q                What to look for, in plain words: "asked about the price", "wants to cancel". (required)
                         --check            Have an AI model read the results and keep only true matches (not the opposite, not only the same subject), each with why. It reads on while they keep matching, up to 1,000. Waits for it: seconds, a minute or two for a thousand.
                         --also             With --check: other ways people say it, searched too, separated by | ("I want my money back|refund me"). At most 5.
                         --no-expand        With --check: search only your words (and --also), not the other phrasings the model writes.
                         --tag              With --check: tag everybody it kept (starts the automations that listen for the tag).
                         --dry-run          With --tag: say how many people would be tagged, and tag nobody.
                         --per-person       Each person once, by their closest text.
                         --limit            1 to 200: 50 by default. With --check, the most matches to keep: 1 to 1,000, 200 by default.
                         --min-score        Leave out texts less close than this, 0 to 1. Around 0.5 and up is usually about the same thing.
                         --since            Only texts sent in at or after this time (2026-11-01T00:00:00Z).
                         --until            Only texts sent in at or before this time.
                         --number           Only texts to this number (its id).
  ai                   Your organization's AI settings: whose key (OpenAI or OpenRouter, its last four characters), the search and check models, whether search by meaning is on, and how many texts it has read. Every AI feature runs on your own key and is billed by your provider; Miss Blue adds nothing.
  ai-models            The AI models your provider offers now, the recommended one first and then newest first, with prices: --kind embedding (what search reads texts with, the default) or check (what checks results).
                         --kind             `embedding` (default) or `check`.
  message              One message, including when it was sent, delivered and read, and the Mac build that handled it.
                         --id               The message id. (required)
                         --wait             Wait until it is `sent`, `delivered` or `read`. Exits with an error if that has not happened in time.
                         --timeout          How long --wait waits: 90s, 5m. A minute by default, at most 10 minutes.
  workspaces           The businesses you belong to.
  projects             The projects in a workspace.
                         --workspace        Workspace id, from `workspaces`. (required)
  activity             Who has been answering a project's numbers, and how much.
                         --project          Project id, from `projects`. The chosen project by default.
                         --days             How far back to count. 1 to 365, 30 by default.
  member-activity      One person: what they sent, who to, and the messages.
                         --project          Project id, from `projects`. The chosen project by default.
                         --user             Whose work to report, from `activity`. (required)
                         --days             How far back to count. 1 to 365, 30 by default.
  problems             Sends that failed, or are still waiting for a Mac.
                         --only             `queued` or `failed`.
  number-check         Whether numbers are real, mobile or landline, and on which carrier, before texting them: a Telnyx lookup for each never looked up (about $0.0015, kept 90 days, free after), and their shape for the rest. Landlines and numbers not in service are marked so nothing texts them.
                         --handles          Phone numbers, separated by commas. Or --file.
                         --file             A CSV or text file of numbers: the column named phone, number, mobile or handle, or else the first.
                         --no-lookup        Only what is already known and the numbers' shapes: free, nothing asked.
                         --out              Write every row to this CSV file and print the counts.
  contact-import       Import contacts from a CSV: a phone (or handle) column and a name (or first_name and last_name) column; every other column is a custom field. Each contact is added to Apple Contacts on the project's lines. With --check-numbers, landlines and numbers not in service are skipped.
                         --file             The CSV, with a header row. (required)
                         --check-numbers    Check every number first (as number-check) and skip what cannot be texted.
  contact-fields       Set custom fields on many of the project's contacts at once, kept with the fields they have; never sent to Apple Contacts. --to with --field puts the same fields on each; --file reads a CSV with a phone (or handle) column and a column for each field. People with no contact are counted as missing; save them first with contact-import. Then announce --field reaches them by value.
                         --to               Phone numbers or email addresses, comma-separated, with --field.
                         --field            A custom field, as name=value, for everybody in --to. Repeat it for more; name= with nothing after it removes one.
                         --file             Or a CSV with a header row: a phone (or handle) column, and each other column a field. An empty cell leaves that field as it is.
  people               A project's people, to analyse and make lists from: who was texted and who never was, by which automations, announcements and scheduled messages, who wrote back, their line type and carrier, tags. A page (up to 1,000) or --all; --out writes a CSV. Filters combine.
                         --handles          These people only: numbers or emails, comma-separated (1,000 at most).
                         --texted           true: texted at least once (a text that reached them); false: never.
                         --never-texted     Only people never texted (as --texted false).
                         --texted-since     Last texted at or after: RFC 3339, or 7d, 12h, 30m ago.
                         --not-texted-since Not texted since (last texted before it, or never): RFC 3339, or 7d, 12h, 30m.
                         --replied          true: ever wrote to the project; false: never.
                         --replied-since    Last wrote at or after: RFC 3339, or 7d, 12h, 30m ago.
                         --got              Got any of these, comma-separated: automation:<id>, announcement:<id>, scheduled:<id>, or a kind alone (automation, announcement, scheduled, api, console, mac).
                         --not-got          Got none of these (as --got).
                         --tag              Carries any of these tags, comma-separated.
                         --not-tag          Carries none of these tags.
                         --list             On any of these lists, by id or name.
                         --not-list         On none of these lists.
                         --opted-out        true or false.
                         --line-type        mobile, landline, voip or toll_free, comma-separated (from number checks).
                         --carrier          The carrier contains this, like t-mobile.
                         --looked-up        false: never number-checked.
                         --contact          true: in the address book; false: not.
                         --search           The number or name contains this.
                         --campaigns        Each person's campaigns too (what got them, with names).
                         --limit            1 to 1000 a page; 500 by default.
                         --cursor           The next_cursor of the page before.
                         --all              Every page, followed to the end.
                         --out              Write every row to this CSV file and print how many.
  conversion           Report a purchase, so the text that won it is credited: the last text the project sent the buyer within the window (7 days). Once per order_id; sending it again changes nothing. stop_runs takes the buyer out of the project's automations; tag tags them.
                         --handle           The buyer's phone number or email. (required)
                         --order-id         Your id for the order. (required)
                         --amount           What it came to, like 747.00. (required)
                         --currency         Three letters; usd when left out.
                         --at               When it happened, with its offset (2026-11-30T14:05:00Z); now when left out.
                         --window-days      How many days back a text can be credited, 1 to 30; 7.
                         --stop-runs        Take the buyer out of the project's automations, calling off what they had queued.
                         --tag              Tag the buyer (starts the automations that listen for it).
  conversions          The purchases reported, newest first, each with the text it is credited to.
                         --from             From this time or date.
                         --to               Before this time or date.
                         --source           Only these: automation:<id>, announcement:<id>, automation, api, console, none (not credited).
                         --handle           One buyer's.
                         --limit            How many, 1 to 500; 100.
                         --cursor           The next_cursor of the page before.
  conversions-summary  What texts sold: purchases and revenue, how much of it credited to a text, and by automation, announcement or kind of send, most revenue first.
                         --from             From this time or date.
                         --to               Before this time or date.
  people-summary       How many of a project's people match the filters (as people takes them): texted, never texted, replied, opted out, contacts, mobile/landline/VoIP, and the top carriers.
                         --handles          These people only: numbers or emails, comma-separated (1,000 at most).
                         --texted           true: texted at least once (a text that reached them); false: never.
                         --never-texted     Only people never texted (as --texted false).
                         --texted-since     Last texted at or after: RFC 3339, or 7d, 12h, 30m ago.
                         --not-texted-since Not texted since (last texted before it, or never): RFC 3339, or 7d, 12h, 30m.
                         --replied          true: ever wrote to the project; false: never.
                         --replied-since    Last wrote at or after: RFC 3339, or 7d, 12h, 30m ago.
                         --got              Got any of these, comma-separated: automation:<id>, announcement:<id>, scheduled:<id>, or a kind alone (automation, announcement, scheduled, api, console, mac).
                         --not-got          Got none of these (as --got).
                         --tag              Carries any of these tags, comma-separated.
                         --not-tag          Carries none of these tags.
                         --list             On any of these lists, by id or name.
                         --not-list         On none of these lists.
                         --opted-out        true or false.
                         --line-type        mobile, landline, voip or toll_free, comma-separated (from number checks).
                         --carrier          The carrier contains this, like t-mobile.
                         --looked-up        false: never number-checked.
                         --contact          true: in the address book; false: not.
                         --search           The number or name contains this.
  person               One of a project's people by number or email: texts, replies, when, line type, carrier, tags, opt-out, and every campaign that got them.
                         --handle           Their number or email, in any form. (required)
  people-campaigns     Every automation, announcement and scheduled send of the project: how many people each reached, failed, and how many wrote back after it.
  people-to-list       Put everybody matching the filters (as people takes them) on a list, made by name if new. If an automation starts on the list it messages each new person, so that needs --confirm after the user says yes.
                         --to-list          The list: id or name (made if there is none). (required)
                         --handles          These people only: numbers or emails, comma-separated (1,000 at most).
                         --texted           true: texted at least once (a text that reached them); false: never.
                         --never-texted     Only people never texted (as --texted false).
                         --texted-since     Last texted at or after: RFC 3339, or 7d, 12h, 30m ago.
                         --not-texted-since Not texted since (last texted before it, or never): RFC 3339, or 7d, 12h, 30m.
                         --replied          true: ever wrote to the project; false: never.
                         --replied-since    Last wrote at or after: RFC 3339, or 7d, 12h, 30m ago.
                         --got              Got any of these, comma-separated: automation:<id>, announcement:<id>, scheduled:<id>, or a kind alone (automation, announcement, scheduled, api, console, mac).
                         --not-got          Got none of these (as --got).
                         --tag              Carries any of these tags, comma-separated.
                         --not-tag          Carries none of these tags.
                         --list             On any of these lists, by id or name.
                         --not-list         On none of these lists.
                         --opted-out        true or false.
                         --line-type        mobile, landline, voip or toll_free, comma-separated (from number checks).
                         --carrier          The carrier contains this, like t-mobile.
                         --looked-up        false: never number-checked.
                         --contact          true: in the address book; false: not.
                         --search           The number or name contains this.
                         --confirm          Add them although an automation on the list will message them.
  lookup               Whether iMessage is known to reach a handle. Answered from your own traffic, not from Apple.
                         --handle           Phone number or Apple ID email. (required)
  typing               Show or hide the typing bubble in a conversation.
                         --chat-id          The conversation. (required)
                         --off              Hide it rather than show it.
  read                 Tell the customer their message was seen. Only when a human has looked.
                         --chat-id          The conversation. (required)
                         --unread           Mark unread again.
  react                Add or remove a tapback on a message.
                         --id               The message id. (required)
                         --reaction         heart, like, dislike, laugh, emphasize, question. Defaults to heart.
                         --remove           Take it back.
  unsend               Unsend a message, inside Apple's two-minute window.
                         --id               The message id. (required)
  edit                 Change what a sent message says, inside Apple's fifteen-minute window; or, for one still waiting in the queue (held for a limit or the T-Mobile cap, say), the words it goes with.
                         --id               The message id. (required)
                         --text             The replacement text. An empty edit is not an unsend, and is refused. (required)
  label                Name a number, so threads say which line they arrived on.
                         --id               The number id. (required)
                         --label            Empty clears it back to the bare handle.
  contacts             Names this project has given handles. Shared by everyone on it.
  name                 Name a handle, or rename one. contact-add does the same and says what it queued for Apple Contacts.
                         --handle           Phone number or Apple ID email. (required)
                         --name             What to call them. (required)
  contact-add          Add a contact, or rename one, and queue them for Apple Contacts on this project's numbers, so Messages shows their name. Prints what was queued and how to check. --field sets their custom fields for messages to use.
                         --handle           Phone number or Apple ID email. (required)
                         --name             Their full name. Or give --first-name and --last-name.
                         --first-name       Their first name.
                         --last-name        Their last name.
                         --field            A custom field, as name=value. Repeat it for more: --field product=Hoodie --field amount=$48. Sets those fields and keeps the others; name= with nothing or only spaces after it removes one. Messages read them as {{ contact.custom.product }}.
                         --no-sync          Save them in Miss Blue only, not in Apple Contacts.
  contact              One contact, and whether Apple Contacts on each of this project's numbers has them yet: queued, synced or failed.
                         --handle           Phone number or Apple ID email. (required)
  contact-sync         Put a saved contact in Apple Contacts again, on each of this project's numbers or one of them, and wait for each to answer. For a number that did not take it.
                         --handle           Phone number or Apple ID email. (required)
                         --from             Only this number id. Every number of this project by default.
  forget               Remove a name from the project's book.
                         --id               The contact id, from `contacts`. (required)
  opt-outs             Everybody this project will not message, and how each asked: a reply Miss Blue understood (keyword) or one added by hand or by key (staff).
  opt-out              Stop messaging somebody who asked not to be messaged, however they asked. Anything already queued to them is cancelled, and every later send to them is refused. Do this whenever somebody asks you to stop, in any words.
                         --handle           Phone number or email address. No saved contact needed. (required)
                         --note             How they asked, for whoever reads the list later.
  opt-out-remove       Message somebody again after they opted out, because they asked to start again: confirm with the person you work for first. Needs a key made by an owner or admin of the organization.
                         --handle           Phone number or email address. (required)
                         --note             How they asked to start again, for example "texted START on 9/27". (required)
  block                Block a phone number or email across the whole organization, saved as a contact or not: nothing is sent to them from any number, and anything queued is cancelled.
                         --handle           Phone number or Apple ID email. (required)
  unblock              Lift a block, so the organization may message this person again. Confirm with the person you work for first. Needs a key made by an owner or admin of the organization.
                         --handle           Phone number or Apple ID email. (required)
  cancel               Cancel a message that has not gone yet: queued, held for review, or waiting for its number to come back.
                         --id               The message id. (required)
  resend               Send a held or failed message again, as it was. Confirm with the person you work for first.
                         --id               The message id. (required)
  resolve              Mark a conversation done. It opens again by itself when they write back.
                         --chat-id          The conversation, from `threads`. (required)
                         --handle           Who the conversation is with. Read from a one-to-one chat_id when left out.
  reopen               Open a conversation that was marked done.
                         --chat-id          The conversation, from `threads`. (required)
                         --handle           Who the conversation is with. Read from a one-to-one chat_id when left out.
  notes                The team's internal notes on a conversation. The customer never sees them.
                         --chat-id          The conversation, from `threads`. (required)
  note                 Leave an internal note on a conversation for the team. The customer never sees it.
                         --chat-id          The conversation, from `threads`. (required)
                         --text             The note. (required)
                         --handle           Who the conversation is with. Read from a one-to-one chat_id when left out.
  note-rm              Remove an internal note. Only one this key, or you, wrote.
                         --id               The note id, from `notes`. (required)
  group-create         Start a group iMessage with two or more people and send its first message. Confirm with the person you work for first.
                         --to               Two or more phone numbers or Apple ID emails, comma separated. (required)
                         --text             The first message. (required)
                         --from             Which of this project's numbers. The only one by default.
  group                One group conversation: its name and who is in it.
                         --chat-id          The conversation, from `threads`. (required)
  group-rename         Name a group conversation, as everybody in it sees it. Confirm with the person you work for first.
                         --chat-id          The conversation, from `threads`. (required)
                         --name             The new name. (required)
  group-add            Add somebody to a group conversation; everybody in it sees them join. Confirm with the person you work for first.
                         --chat-id          The conversation, from `threads`. (required)
                         --handle           Phone number or Apple ID email. (required)
  group-remove         Take somebody out of a group conversation; everybody in it sees them leave. Confirm with the person you work for first.
                         --chat-id          The conversation, from `threads`. (required)
                         --handle           Phone number or Apple ID email. (required)
  templates            The project's saved message templates.
  template-add         Save a message template. It can use {{ variables }}: see `template-variables`.
                         --name             What to call it. (required)
                         --text             The message. (required)
  template-update      Change a saved template's name and text.
                         --id               The template id, from `templates`. (required)
                         --name             What to call it. (required)
                         --text             The message. (required)
  template-rm          Delete a saved template.
                         --id               The template id, from `templates`. (required)
  template-preview     Show how a message with {{ variables }} reads for one contact, or for somebody with no details.
                         --text             The message. (required)
                         --handle           A saved contact to fill it in for.
  test-send            Send every version of an announcement or an automation's step, or a text, to one test phone, filled in for a saved contact: what each person will get, read on your own phone before a launch. Each goes as one of your own sends (opt-outs, blocks and the number's pace apply); a second copy of one still on its way waits for the first to land.
                         --to               The test phone every version goes to. (required)
                         --as               The saved contact whose details fill in {{ variables }}; the test phone itself when left out.
                         --announcement     An announcement's id: its versions, or its one text.
                         --automation       An automation's id: a step's versions, or its one text.
                         --step             With --automation: the step, by its number in the flow from 1; the first that sends a message when left out.
                         --text             Or one text to send as written, variables filled in.
                         --number           The number to send from; the announcement's or automation's own when left out.
                         --label            Begin each with its letter ("A: ") so ten in a row are told apart.
  template-variables   The {{ variables }} a message can use in this project, custom fields included.
  project              This project: its numbers, its settings, and your role in it.
  project-rename       Rename this project. Needs a key made by an owner or admin.
                         --name             The new name. (required)
  setting              Change one project setting: opt-out-detection on or off, auto-typing on or off, one-automation-at-a-time on or off (nobody is started on a list or tag automation while partway through another), links-need-reply on or off (a text with a link is refused to anybody who has never written to this project), waiting-alert in minutes or off (tell the project's webhooks, as conversation.waiting, about somebody who has waited that long for a reply), or sender-routing single or round-robin. Turning opt-out detection off, and sender routing, need a key made by an owner or admin.
                         --name             opt-out-detection, auto-typing, one-automation-at-a-time, links-need-reply, waiting-alert or sender-routing. (required)
                         --value            on or off; single or round-robin for sender-routing; minutes (5 to 1440) or off for waiting-alert. (required)
  link-tagging         How this project's links are tagged with where they came from (UTM), so its site can tell which text, announcement or flow step sent a visitor. With no flags it shows the setting. Only links to the project's own --domains are tagged; a parameter a link already has is kept; nothing personal goes in the address. Changing it needs a key made by an owner or admin.
                         --on               Tag links. The first time, give --domains as well.
                         --off              Stop tagging links. The rest of the setting is kept.
                         --domains          Your own domains, comma-separated, replacing the list: coreagerx.com,superhealthyrx.com. Each covers its subdomains.
                         --source           utm_source. sms unless you say otherwise.
                         --medium           utm_medium. text unless you say otherwise.
                         --click-id         on or off: add mb_mid=<message id> to each link, to join a visit to the exact message. Off by default.
                         --params           More parameters, name=value comma-separated, replacing the ones set before: ref=missblue. `none` clears them.
  sending-stats        Each of this project's numbers: sent and received today, how many new people it has messaged of its daily limit, how many first messages are waiting, and when it can message the next new person (next_new_contact_at). An iMessage number's queue too: how many wait, how many are held and till when, when the last goes (clears_at), and whether its Mac can send now.
  carrier-limits       What T-Mobile's daily cap and the organization's own T-Mobile allowance are doing to this project's Twilio lines: texts to T-Mobile today (our count, a guide), whether the cap was reached and until when, the automated allowance used, how many texts are held and until when, and each line's queue with the soonest it could clear.
  traffic              Messages in and out over time, per day.
                         --days             How far back to count. 1 to 90, 30 by default.
  report               The project's outreach report: reach, replies and response times.
                         --days             How far back to count. 1 to 90, 30 by default.
  webhook-on           Turn a webhook endpoint back on.
                         --id               The endpoint id, from `webhooks`. (required)
  webhook-off          Pause a webhook endpoint without deleting it.
                         --id               The endpoint id, from `webhooks`. (required)
  list-rename          Rename a list, or change its description.
                         --list             The list's name or id, from `lists`. (required)
                         --name             The new name. (required)
                         --description      What the list is for.
  list-delete          Delete a list. The contacts on it are kept.
                         --list             The list's name or id, from `lists`. (required)
  audience             Which lists and tags one person is on in this project.
                         --handle           Phone number or Apple ID email. (required)
  number               One of this project's numbers: its handle, label and whether it is on iMessage now.
                         --from             Which of this project's numbers. The only one by default.
  number-profile       Set the name people see for a number in iMessage. Everybody it messages sees the change: confirm with the person you work for first.
                         --from             Which of this project's numbers. The only one by default.
                         --first-name       First name. (required)
                         --last-name        Last name.
  call-forwarding      Where calls to a number are forwarded, if anywhere.
                         --from             Which of this project's numbers. The only one by default.
  call-forward         Ask for calls to a number to be forwarded to another phone. It is a request staff carry out, and a number gets two a month: confirm with the person you work for first.
                         --from             Which of this project's numbers. The only one by default.
                         --to               The phone number to forward to. (required)
  unread               How many conversations have messages you have not read. Needs a signed-in person (mb login): a key reads nothing, so it always sees 0.
  location-request     Ask somebody to share their location in Find My. Confirm with the person you work for first.
                         --chat-id          The conversation, from `threads`. (required)
                         --to               Their phone number or Apple ID email. (required)
  location             Somebody's shared location, when they have shared it.
                         --chat-id          The conversation, from `threads`. (required)
                         --to               Their phone number or Apple ID email. (required)
  sync                 Read a number's conversations from its Mac again, to fill in anything missed.
                         --from             Which of this project's numbers. The only one by default.
  webhooks             The endpoints this project sends events to.
  webhook-add          Register where events should go.
                         --url              https, and not a private address. (required)
  webhook-rm           Stop sending to an endpoint.
                         --id               The endpoint id. (required)
  deliveries           What we tried to send an endpoint, and what came back.
                         --id               The endpoint id. (required)
  announcements        Announcements (blasts) in this project, with how each is going.
  announce             Draft an announcement (one message to many people) and preview it. Sends nothing. Show the user the preview (how many people, how many are first contacts and how long their pacing takes, who is left out) and the exact text before `announce-send`.
                         --text             The message. Everybody gets the same words. (required)
                         --to               Phone numbers or emails, separated by commas.
                         --list             List ids or names, separated by commas. Everybody on them now.
                         --tag              Tags, separated by commas. Everybody carrying them now.
                         --field            Everybody whose contact has this custom field value now, exactly (case counts), as name=value. Repeat it for more, and all must match: --field plan=gold --field lead_source=fair. Added to --to, --list and --tag, not narrowing them.
                         --from             Number id to send from; `auto` for every number of the project, each person from the one the project's routing gives them (as an automation on Auto); or several ids separated by commas, Auto among only those. Defaults to your only number.
                         --title            An internal name. Nobody receiving it sees this.
                         --at               When to start, with a UTC offset: 2026-10-02T09:00:00-05:00. Otherwise when sent.
                         --time-zone        The zone --at was chosen in, like America/Chicago. Shown in the console.
                         --reply-window-hours How long a reply still counts as a reply to it. 1 to 720, 72 by default.
                         --skip-texted-hours Leave out anybody this project texted in the last this many hours (1 to 720), or has a text on its way to, as each comes to be sent: they are skipped, saying why. Off unless given.
                         --exclude-tags     Leave out anybody carrying one of these tags (up to 20, separated by commas): skipped when it is drafted, saying which tag, and again as each comes to be sent, so somebody tagged later is left out too. For people who complained, asked for a refund, or already have a plan.
                         --text-b           An A/B test: version B of the message. --text is version A. Each person gets one.
                         --text-c           Version C, with --text-b, for an A/B test.
                         --versions         Versions B onward, for a test of up to ten (A to J) with --text as A: a JSON list of texts, like '["B", "C", "D"]'. Instead of --text-b/--text-c.
                         --weights          Each version's share of the list, in percent, A first: 50,30,20. An even split unless given.
                         --test-first       Send the versions to this share of the list first, like 20%, then the rest the one with the best reply rate. 5% to 50%.
                         --pick-after       With --test-first: how long after the test has gone out to pick, like 4h. 1h to 72h, 4h by default.
  announce-send        Send a drafted announcement. Prints the preview again. Only after the user has seen the preview and the text and explicitly said yes: pass confirm. Without it nothing is sent.
                         --id               The announcement id, from `announce` or `announcements`. (required)
                         --confirm          The user said yes to this preview. Without it, nothing is sent.
  announce-cancel      Cancel an announcement. One already sending stops; what went out stays out.
                         --id               The announcement id. (required)
  scheduled            Messages scheduled for later, and what became of them: latest first, a page of up to 1,000 with `total` and `next_cursor`, --all for every page, or --id for one.
                         --id               One scheduled message, with its status and sent_message_id.
                         --status           Only these, comma-separated: pending, sending, sent, cancelled, failed.
                         --from             Only those due at or after this time (RFC 3339).
                         --to               Only those due before this time (RFC 3339).
                         --recipient        Only those to this phone number or email.
                         --order            `newest` (default) or `soonest`.
                         --limit            1 to 1000 a page; 500 by default.
                         --cursor           The next_cursor of the page before.
                         --all              Every page, followed to the end, as one list.
  schedule             Schedule one message for later. Pick a time that suits the recipient where they are.
                         --to               Phone number or Apple ID email. (required)
                         --text             The message. (required)
                         --at               When, with the recipient's UTC offset: 2026-10-02T09:00:00-05:00. (required)
                         --time-zone        The zone the time was chosen in, like America/Chicago. Shown in the console.
                         --from             Number id to send from. Defaults to your only number.
                         --no-tag-links     Send its links as written, when the project tags links (`mb link-tagging`).
  schedule-cancel      Cancel a scheduled message that has not gone yet.
                         --id               The scheduled message id, from `scheduled`. (required)
  verify               Hand out a phone verification code. The person texts the six digits to your number (the link types them), which proves they hold that phone. Returns the code, the sms: link, and a hosted page (`url`) to send them to.
                         --phone            Accept the code only from this phone, like +15551234567.
                         --reference        Your own id for it (a user, a signup), handed back untouched.
                         --business-name    What the page and the reply call you. Defaults to your organization's name.
                         --return-url       An https address the hosted page sends them to once verified.
                         --expires-in       Seconds the code lasts, 60 to 3600. Default 600.
                         --reply-text       What your number answers once they are verified, instead of the default.
                         --no-reply         Send no answer once they are verified.
                         --from             Number id the code is texted to. Defaults to the project's only number that can take codes.
  verification         One phone verification: pending, verified, expired or cancelled, and the phone it came from.
                         --id               The verification id, from `verify`. (required)
  verifications        This project's latest phone verifications, and its numbers that can take codes.
  verify-cancel        Withdraw a phone verification code that has not been used.
                         --id               The verification id, from `verify`. (required)
  text-us-button       The script tag for a Text us chat button on a website, so visitors text your number first: Messages on a phone, a QR code on a computer. Prints the snippet to paste before </body>; nothing is sent.
                         --name             Who they are texting, shown in the panel: your business's name.
                         --message          The first line typed for them. Default: Hi! I have a question.
                         --label            The button's words. Default: Text us.
                         --color            The button's colour, #rrggbb.
                         --from             Number id to text. Defaults to your only number.
  automations          Automations in this project: what starts each, its steps, and whether it is on.
  automation           One automation, and what switching it on would do: who it reaches now and how long first contacts take.
                         --id               The automation id, from `automations`. (required)
  automation-create    Create an automation, switched off. A keyword reply, or a message when somebody joins a list or gets a tag, then a wait, then a follow-up only if they did not reply. A list or tag automation sends from Auto unless given a number. --hours keeps it to business hours. Only for people who asked to hear from this business.
                         --name             What to call it. Required unless --file has one.
                         --file             A JSON file with the whole automation, as the API takes it. Other flags are ignored.
                         --keyword          Reply when somebody texts one of these words. Separated by commas.
                         --list             Start when somebody joins this list. Id or name.
                         --tag              Start when somebody gets this tag.
                         --trigger          Or `first_message` (somebody new writes) or `conversation_opened` (any message).
                         --text             The first message it sends. Required unless --file.
                         --wait             How long before the follow-up: 30m, 36h, 2d. Up to 31 days.
                         --follow-up        A second message after --wait. By default only if they have not replied since the first.
                         --follow-up-if     When the follow-up goes: `not_replied_since_last` (the default), `not_replied` (since it started), `replied_since_last` or `replied`.
                         --follow-up-anyway Send the follow-up whether or not they replied.
                         --text-b           An A/B test: version B of the first message. --text is version A. Each person gets one version, and keeps it for the follow-up.
                         --text-c           Version C of the first message, with --text-b.
                         --versions         Versions B onward, for a test of up to ten (A to J) with --text as A: a JSON list of texts, like '["B", "C", "D"]'. Instead of --text-b/--text-c.
                         --weights          Each version's share of new people, in percent, A first: 50,30,20. Also the follow-up's when it has as many versions. An even split unless given.
                         --follow-up-b      Version B of the follow-up. People on B hear it; anybody on C hears A where there is no C.
                         --follow-up-c      Version C of the follow-up, with --follow-up-b.
                         --follow-up-versions Versions B onward of the follow-up, as --versions is for the first message.
                         --from             Number id it sends from. A list or tag automation without one sends from Auto: each person gets the best of this project's numbers.
                         --stop-on-reply    End a person's run as soon as they reply. On unless you pass --stop-on-reply false.
                         --allow-repeat     Let the same person go through it more than once.
                         --skip-recent-days A list or tag automation leaves out anybody who wrote to this project in the last this many days (1 to 365), since they are already talking to you. `off` turns it off. 7 on a new list or tag automation unless given, except with --file, which is saved as written.
                         --skip-texted-hours A list or tag automation leaves out anybody this project texted in the last this many hours (1 to 720), or has a text on its way to, so a second campaign does not text them again the same day. `off` turns it off. Off unless given.
                         --first-per-day    At most this many people a day (1 to 100000) get its first message; the rest wait for the next day, in the order they joined. Follow-ups to people already in it are never held. A day in its sending hours' time zone, or Pacific without. `off` turns it off. Off unless given.
                         --exit-tags        Tags that keep people out, separated by commas, like paid,booked. It does not start for anybody with one, and anybody in it leaves when one is added, with what it had waiting called off. `none` clears them.
                         --on-finish-tag    Tag people when their run of this automation ends, like finished, so an automation started by that tag picks them up. Only runs that end from now on are tagged. `none` turns it off.
                         --on-finish-if     Whose ends get --on-finish-tag: never_replied (nothing came in from them during the run, or in the day after it ended, so they are tagged a day after they finish; the default), replied, or any.
                         --hours            Only send between these times, like 08:00-18:00 or 9am-5pm. A message due outside them waits until they open; what starts it still starts it at any time.
                         --time-zone        The zone --hours are in, like America/Chicago. Eastern (America/New_York) unless given.
                         --days             The days it sends on, with --hours: mon-fri, mon,wed,fri or weekends. Every day unless given.
                         --any-time         Send at any hour, with no --hours. The default.
  automation-update    Change an automation. Pass only what changes: --name, --from, --stop-on-reply, --allow-repeat, --skip-recent-days, --skip-texted-hours, --exit-tags, --on-finish-tag, --on-finish-if, --reply-rules or the hours flags alone keep its trigger and steps; a trigger flag replaces the trigger; --text and the follow-up flags replace the steps; --file replaces the whole thing. People partway through keep their step number.
                         --id               The automation id. (required)
                         --file             A JSON file with the whole automation, as the API takes it.
                         --name             A new name.
                         --keyword          Reply when somebody texts one of these words. Separated by commas.
                         --list             Start when somebody joins this list. Id or name.
                         --tag              Start when somebody gets this tag.
                         --trigger          Or `first_message` (somebody new writes) or `conversation_opened` (any message).
                         --text             A new first message. Replaces the steps, with the follow-up flags.
                         --wait             How long before the follow-up: 30m, 36h, 2d. Up to 31 days.
                         --follow-up        A second message after --wait. By default only if they have not replied since the first.
                         --follow-up-if     When the follow-up goes: `not_replied_since_last` (the default), `not_replied` (since it started), `replied_since_last` or `replied`.
                         --follow-up-anyway Send the follow-up whether or not they replied.
                         --text-b           An A/B test: version B of the first message, with --text as A. Replaces the steps.
                         --text-c           Version C of the first message, with --text-b.
                         --versions         Versions B onward, for a test of up to ten (A to J) with --text as A: a JSON list of texts, like '["B", "C", "D"]'. Instead of --text-b/--text-c.
                         --weights          Each version's share of new people, A first: 50,30,20. To change only the weights, use `variant-weights`.
                         --follow-up-b      Version B of the follow-up.
                         --follow-up-c      Version C of the follow-up, with --follow-up-b.
                         --follow-up-versions Versions B onward of the follow-up, as --versions is for the first message.
                         --from             Number id it sends from, or `auto` for Auto.
                         --stop-on-reply    End a person's run as soon as they reply: true or false. Absent keeps what it has.
                         --allow-repeat     Let the same person go through it more than once.
                         --skip-recent-days A list or tag automation leaves out anybody who wrote to this project in the last this many days (1 to 365), since they are already talking to you. `off` turns it off. 7 on a new list or tag automation unless given, except with --file, which is saved as written.
                         --skip-texted-hours A list or tag automation leaves out anybody this project texted in the last this many hours (1 to 720), or has a text on its way to, so a second campaign does not text them again the same day. `off` turns it off. Off unless given.
                         --first-per-day    At most this many people a day (1 to 100000) get its first message; the rest wait for the next day, in the order they joined. Follow-ups to people already in it are never held. A day in its sending hours' time zone, or Pacific without. `off` turns it off. Off unless given.
                         --exit-tags        Tags that keep people out, separated by commas, like paid,booked. It does not start for anybody with one, and anybody in it leaves when one is added, with what it had waiting called off. `none` clears them.
                         --on-finish-tag    Tag people when their run of this automation ends, like finished, so an automation started by that tag picks them up. Only runs that end from now on are tagged. `none` turns it off.
                         --reply-rules      What it answers at once when somebody it texted writes back: a JSON array of rules, @file.json, or none. Each rule is {"name": "yes", "when": "yes" | "no" | "any_of", "words": [...] (any_of), "after_step": 1 (optional), "reply": "text"}. A stop never matches; each rule answers a person once.
                         --on-finish-if     Whose ends get --on-finish-tag: never_replied (nothing came in from them during the run, or in the day after it ended, so they are tagged a day after they finish; the default), replied, or any.
                         --hours            Only send between these times, like 08:00-18:00 or 9am-5pm. Keeps its zone and days unless you change them.
                         --time-zone        The zone its hours are in, like America/Chicago. Eastern (America/New_York) for new hours unless given.
                         --days             The days it sends on: mon-fri, mon,wed,fri or weekends. Needs hours, given now or already set.
                         --any-time         Clear its hours: send at any time again.
  automation-on        Switch an automation on. Show the user what it will send and who it reaches first. With include_existing it also messages everybody already on the list or tag, which needs confirm after the user says yes.
                         --id               The automation id. (required)
                         --include-existing Also start it for everybody already on the list or carrying the tag.
                         --confirm          The user said yes to messaging everybody already there.
  automation-off       Switch an automation off. Everybody partway through it stops. Texts they already had queued still go unless call_off_queued.
                         --id               The automation id. (required)
                         --call-off-queued  Also call off the texts its runs had already queued.
  automation-schedule  Set when an automation switches itself on and off, for a sale or offer with a deadline. At its end it stops everybody partway through and calls off their queued texts, so nothing goes after it. With include_existing its start also messages everybody already on the list or tag, which needs confirm after the user says yes.
                         --id               The automation id. (required)
                         --starts-at        When it switches on: a time with its offset, like 2026-12-01T09:00:00-05:00. none clears it. Left out: kept as it is.
                         --ends-at          When it switches off: a time with its offset, like 2026-12-01T23:59:00-05:00. none clears it. Left out: kept as it is.
                         --include-existing At its start, also start it for everybody already on the list or carrying the tag.
                         --confirm          The user said yes to messaging everybody already there at its start.
                         --clear            Clear both times.
  automation-delete    Delete an automation and everything partway through it. Ask the user first.
                         --id               The automation id. (required)
  automation-runs      Who is in an automation and how far they got, or which automations are messaging one person.
                         --id               The automation id. Required unless --handle.
                         --status           Only `running`, `done`, `stopped` or `failed`.
                         --outcome          Only runs that ended this way: `completed`, `replied`, `stopped`, `number_left`, `gave_up` or `failed`.
                         --handle           Instead: what is running for this person right now, across automations.
                         --limit            How many to show. 1 to 500, 100 by default.
                         --offset           How many to skip, for the next page.
  automation-status    One person and this project's automations: which they are in, how the last ones ended and why, whether they are free to start one, and for each automation whether it would start for them now or what stops it.
                         --handle           Their phone number or email. (required)
  automation-stats     How an automation is doing, step by step: sent, delivered, read (opened), replied and opted out, with reply and opt-out rates, and how people's runs ended. Read only counts people with read receipts on, so it is at least that many.
                         --id               The automation id, from `automations`. (required)
                         --days             Count messages sent in the last this many days. 1 to 365, 30 by default.
                         --all              Count everything since the automation began, instead of --days.
                         --variant          Only this version of each step's text, for A/B/C tests.
  variant-use          "Use this one" in an A/B/C test. For an automation, one step's version for everybody who reaches that step from now on (weights 100/0/0), including people given another version earlier; the others' results stay. For an announcement, everybody not yet sent gets it, which ends a test first's wait. Ask the user first.
                         --automation       The automation id. Or --announcement.
                         --step             With --automation: the step's number, from 1, as `automation-stats` numbers it.
                         --announcement     The announcement id, instead of --automation.
                         --letter           The version: a letter from A to J. (required)
  variant-weights      Change the weights of an automation's A/B/C test, on the first step with versions (later steps follow its split). They decide the version of people who reach it from now on; anybody already given a version keeps it.
                         --automation       The automation id. (required)
                         --step             The step's number, from 1, as `automation-stats` numbers it. (required)
                         --weights          Each version's share in percent, A first, adding up to 100: 70,30 or 50,30,20. (required)
  automation-replies   Which texts got the replies: who answered an automation, what they said and when, the message they answered, and a link to the conversation. Newest first.
                         --id               The automation id, from `automations`. (required)
                         --step             Only replies to this step's messages: its number, from 1, as `automation-stats` numbers it.
                         --days             Only replies to messages sent in the last this many days. All of them by default.
                         --variant          Only replies to this version of the text, for A/B/C tests.
                         --limit            How many to show. 1 to 100, 25 by default.
                         --cursor           `next_cursor` from the page before, for the next page.
  automation-enroll    Start an automation for people now, whatever its trigger, and say for each whether it started or why not (already in it, an exit tag, wrote in recently, in another automation). --dry-run says the same and starts nobody.
                         --id               The automation id. (required)
                         --handle           One person's phone number or email.
                         --handles          Several, separated by commas.
                         --file             A CSV or text file of numbers (the phone column, or the first).
                         --dry-run          Say who would start and why not, starting nobody.
  automation-stop      Take people out of automations: one person from one (--id --handle), or a list from every automation they are in (--handles or --file, and --id to narrow), calling off what each had waiting. Everybody else carries on.
                         --id               The automation id, or several separated by commas (not --id repeated). Absent: every automation of the project.
                         --handle           One person's phone number or email.
                         --handles          Several, separated by commas.
                         --file             A CSV or text file of numbers (the phone column, or the first).
                         --reason           Why, as each run will say. Default: removed from its flows by hand.
  lists                Lists in this project, and how many people are on each.
  list-create          Make a list.
                         --name             Unique in this project. (required)
                         --description      What it is for.
  list-members         Who is on a list, newest first: a page of up to 1,000 with `total` and `next_cursor`, or with --all every member.
                         --list             List id or name. (required)
                         --limit            1 to 1000 a page; 500 by default.
                         --cursor           The next_cursor of the page before.
                         --all              Every page, followed to the end, as one list.
  tag-people           Who carries a tag, newest first: a page of up to 1,000 with `total` and `next_cursor`, or with --all everybody.
                         --tag              The tag. (required)
                         --limit            1 to 1000 a page; 500 by default.
                         --cursor           The next_cursor of the page before.
                         --all              Every page, followed to the end, as one list.
  list-add             Add people to a list. If an automation starts on this list, each new person is messaged, so that needs confirm after the user says yes.
                         --list             List id or name. (required)
                         --handles          Phone numbers or emails, separated by commas. (required)
                         --confirm          The user said yes to the automation messaging them.
  list-remove          Take somebody off a list. An automation they are in carries on.
                         --list             List id or name. (required)
                         --handle           Their phone number or email. (required)
  tags                 Tags in this project, and how many people carry each.
  tag                  Tag people. If an automation starts on this tag, each newly tagged person is messaged, so that needs confirm after the user says yes.
                         --tag              The tag. Case and extra spaces do not matter. (required)
                         --handles          Phone numbers or emails, separated by commas. (required)
                         --confirm          The user said yes to the automation messaging them.
  untag                Take a tag off somebody.
                         --tag              The tag. (required)
                         --handle           Their phone number or email. (required)

  mcp                  Serve MCP over stdio, exposing every command above as a tool.
                         --project <id>    Pin the project this agent acts on.

DOCS
  https://missblue.dev/docs
```

## Documentation

https://missblue.dev/docs/cli
