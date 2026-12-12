# Mail

Mail endpoints manage dxmail, the doxx.net email forwarding service. dxmail is forwarding, not a mailbox: you pick one name, you get that name on every service domain (`name@dxmail.ai`, `name@dxmail.si` and `name@dx.email`), `name+anything@` works without creating anything, and every message is scanned and forwarded to one or two inboxes you already read (Gmail, iCloud, Outlook, Fastmail, your own). Mail judged unwanted is still forwarded, marked so one filter in your inbox files it. You can also put names on a domain you own, and write to anyone as your dxmail address.

There is nothing to read on doxx.net: no inbox, no folders, no held mail. The API holds your name, your inboxes and a few switches.

**Words.** The API and this page use more than one word for the same thing. What each means:

| You will see | It is |
|--------------|-------|
| name, alias, the `local` parameter and field, `alias_id` | The part before the `@` of an address you receive mail at (`yourname` in `yourname@dxmail.ai`). `alias_id` is the `id` of an alias object |
| inbox, destination, `dest_id` | The real mailbox your mail is forwarded to (`you@gmail.com`). `dest_id` is the `id` of a destination |
| verified | Proven with a code (an inbox) or a TXT record (a domain). An inbox can be verified and still not in use: `live` says whether mail goes there now |
| unwanted | Judged spam, scam, phishing, a malware lure or a flood. Still forwarded, marked so a filter can file it |
| forward, relay | The two ways mail of your own domain is delivered: to the account's inboxes, or to the domain's own mail host for the same address |

## Plans, Roles and Limits

**Plan.** Email forwarding needs an active paid plan. The verbs that start or extend forwarding answer HTTP 403 with `error_code` `plan_required` without it: `mail_setup`, `mail_destination_add`, `mail_destination_verify`, `mail_destination_change`, `mail_domain_add`, `mail_domain_verify`, `mail_domain_mode`, `mail_domain_delivery`, `mail_alias_add`. Everything a lapsed account needs to look at or wind down its forwarding stays open: the read verbs, pause, tag deny, subject tags, the delete verbs and cancelling a change. `mail_status` reports `entitled`; `mail_egress_status` reports `enabled` for sending.

**Roles.** See [Authentication](../authentication.md) for token roles.

| Role | Mail verbs |
|------|-----------|
| any token (`read-only` and up) | `mail_catalog`, `mail_status`, `mail_alias_list`, `mail_domain_list`, `mail_filter_recipe`, `mail_stats`, `mail_trace`, `mail_egress_status`, `mail_tag_deny` with `sub_action=list`, `mail_feedback` with `sub_action=list` |
| `net-admin` or `mail-manager` | `mail_alias_pause`, `mail_tag_deny` (`add`, `remove`) |
| `mail-manager` | `mail_setup`, `mail_alias_subject_tags`, `mail_alias_suspicious`, `mail_feedback` (reporting), `mail_address_claim`, `mail_destination_add`, `mail_destination_verify`, `mail_destination_delete`, `mail_destination_change`, `mail_destination_change_cancel` (with `change_id`), `mail_domain_add`, `mail_domain_verify`, `mail_domain_mode`, `mail_domain_delivery`, `mail_domain_delete`, `mail_alias_add`, `mail_alias_delete` |
| none (link token from a mail, POST only) | `mail_destination_change_cancel` (with the link token), `mail_destination_change_approve`, `mail_destination_not_me` |

**`mail-manager` is the role made for mail.** A `mail-manager` token may call every verb on this page, and outside it only `auth`, `version_check`, `user_list_tokens` (which shows it its own row), `get_profile` and `tos_status`. It can do nothing else: no tunnel, DNS, firewall, device, server, token or billing calls, not even their list verbs; any other trigger answers HTTP 403 `insufficient_role` with `error_code` `mail_manager_restricted` and the allowed list. It is the role to give an agent that only handles your email. Create one in the portal or app (Account > Auth Tokens, role Mail Manager) or with [`create_token`](tokens.md#create_token) and `role=mail-manager`.

An `admin` token passes every check on this page too. `net-admin` and `mail-manager` stand side by side under `admin`, neither includes the other: a `net-admin` token can pause a name and block plus-tags, as it always could, and is refused with `insufficient_role` at the verbs in the `mail-manager` row.

Bot tokens and device tokens cannot call mail verbs.

**Limits.** `mail_catalog` returns the current numbers (`mail_egress_status` those for sending); these are the ones in effect today.

| Limit | Value |
|-------|-------|
| Names on the service domains | 1 per account, issued on `dxmail.ai`, `dxmail.si` and `dx.email` together |
| Inboxes (destinations) | 2 verified per account |
| Verification code | 6 digits, good for 15 minutes, 3 tries |
| Verification mails | 1 per minute and 5 per day per account, 3 per day per inbox, 10 unverified inboxes per 30 days |
| Destination change | takes effect after 72 hours |
| Blocked plus-tags | 200 per name |
| Your own domains | 5 per account, 50 names per domain |
| Message size | 26214400 bytes (25 MiB) |
| Sending from your address | 5 first contacts per day and 2 per hour, 100 replies per day, 20 per day to one correspondent |

---

## Quickstart

Six calls take an account from nothing to mail arriving in your inbox. You need a `mail-manager` token (or an `admin` one) on a paid plan, `curl` and `jq`.

**If you are an agent doing this for someone**, three things are theirs, not yours:

- **The token.** Ask for one with the `mail-manager` role: it covers every mail verb and nothing outside mail except reading. An `admin` token works too, and is more than this needs. A `net-admin` token, the role the API manifest suggests for network work, can only pause a name and block plus-tags; `mail_setup` answers HTTP 403 `insufficient_role` with it.
- **The name** (step 2). It is chosen once and cannot be changed, so ask which name they want before you call `mail_setup`.
- **The code and the filter** (steps 4 and 5). The 6-digit code is mailed to their inbox, not returned to you: ask them to read it to you within 15 minutes (3 tries). The filter is made by them in their own mailbox settings; no call can make it. Give them `recipe.filter` and `recipe.steps` exactly as returned.

```bash
TOKEN="your_auth_token"
```

### Step 1: See what is on offer (`mail_catalog`)

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_catalog=1&token=$TOKEN" | jq '{domains, rules: .naming.rules, limits}'
```

```json
{
  "domains": [
    "dxmail.ai",
    "dxmail.si",
    "dx.email"
  ],
  "rules": [
    "3 to 40 characters: letters a to z, digits, and . _ - between them.",
    "Starts and ends with a letter or a digit.",
    "No two separators in a row.",
    "Separators and look-alike characters do not make a new name: j.smith, jsmith and jsm1th are one name."
  ],
  "limits": {
    "code_attempts": 3,
    "code_digits": 6,
    "code_life_minutes": 15,
    "codes_per_address_per_day": 3,
    "codes_per_day": 5,
    "codes_per_minute": 1,
    "denied_tags": 200,
    "destination_address_length": 254,
    "destination_change_hours": 72,
    "destinations": 2,
    "max_message_bytes": 26214400,
    "names": 1,
    "unverified_per_30_days": 10
  }
}
```

### Step 2: Pick your name (`mail_setup`)

One name per account, chosen once. It cannot be changed or released later, and it is never issued to anyone else.

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_setup=1&token=$TOKEN&local=yourname" | jq .
```

```json
{
  "addresses": [
    "yourname@dxmail.ai",
    "yourname@dxmail.si",
    "yourname@dx.email"
  ],
  "alias": {
    "id": 42,
    "local": "yourname",
    "paused": false
  },
  "live_destinations": 0,
  "plus_hint": "Add +anything after your name for a disposable address.",
  "status": "success"
}
```

You now have all three addresses. Plus-tags need no call: `yourname+shop@dxmail.ai`, `yourname+bank@dxmail.si` and `yourname+news@dx.email` already work, and each message says which address it was sent to (`X-Dxmail-Alias`). A name that is reserved, taken, or reads like one that is (`j.smith`, `jsmith` and `jsm1th` are one name) is refused with HTTP 409 `name_unavailable`: pick another.

### Step 3: Add the inbox to forward to (`mail_destination_add`)

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_destination_add=1&token=$TOKEN" \
  --data-urlencode "address=you@gmail.com" | jq .
```

```json
{
  "code_attempts": 3,
  "code_life_minutes": 15,
  "destination": {
    "address": "you@gmail.com",
    "code_expires_at": "2026-12-08T14:35:00Z",
    "id": 7,
    "provider": "gmail",
    "verified": false
  },
  "message": "A 6-digit code is on its way to that inbox. It is good for 15 minutes.",
  "status": "success"
}
```

The code arrives by mail in that inbox, usually within a few seconds. Note `destination.id`: it is the `dest_id` of the next call. No code after a minute? Call `mail_destination_add` again with the same address for a new one (one code a minute).

### Step 4: Verify the inbox (`mail_destination_verify`)

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_destination_verify=1&token=$TOKEN&dest_id=7&code=123456" | jq .
```

```json
{
  "destination": {
    "address": "you@gmail.com",
    "id": 7,
    "live": true,
    "provider": "gmail",
    "verified": true
  },
  "live": true,
  "next": "",
  "recipe": {
    "provider": "gmail",
    "title": "Gmail",
    "filter": "deliveredto:you+dxspam@gmail.com OR list:unwanted.dxmail.ai",
    "steps": [
      "Open Gmail in a browser, select the gear, then See all settings.",
      "Open Filters and Blocked Addresses and choose Create a new filter.",
      "Paste the filter text into Has the words, then choose Create filter.",
      "Tick Skip the Inbox (Archive it) and Apply the label, pick a label or folder such as dxmail unwanted, then choose Create filter."
    ],
    "note": "Unwanted mail then goes to that label instead of your inbox. Nothing is deleted.",
    "spam_address": "you+dxspam@gmail.com",
    "list_id": "unwanted.dxmail.ai"
  },
  "status": "success"
}
```

`live: true` means mail to your addresses is forwarded to this inbox from now on. A confirmation mail with the same filter text is sent to the inbox.

### Step 5: Make the one filter in your inbox (`mail_filter_recipe`)

dxmail forwards everything, including what it judges unwanted. Unwanted mail is marked two ways so your own inbox can file it: it is addressed to `you+dxspam@...` when your provider accepts plus addresses, and it carries `List-Id: <unwanted.dxmail.ai>`. Make one filter, once, in each inbox. The recipe for an inbox is returned by step 4 and at any time by:

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_filter_recipe=1&token=$TOKEN&dest_id=7" | jq .recipe
```

Before you have a destination, `provider=` returns a sample (`gmail`, `icloud`, `outlook`, `yahoo`, `fastmail`, `other`):

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_filter_recipe=1&token=$TOKEN&provider=gmail" | jq -r .recipe.filter
```

```
deliveredto:you+dxspam@gmail.com OR list:unwanted.dxmail.ai
```

What to set, per provider (`you@...` stands for your inbox; the API returns the text with your own address in it):

| Inbox | Filter text | Where it goes |
|-------|-------------|---------------|
| **Gmail** | `deliveredto:you+dxspam@gmail.com OR list:unwanted.dxmail.ai` | Gear > See all settings > Filters and Blocked Addresses > Create a new filter. Paste into **Has the words**, Create filter, then tick **Skip the Inbox (Archive it)**, **Apply the label** (for example `dxmail unwanted`) and **Never send it to Spam**. |
| **iCloud Mail** | `you+dxspam@icloud.com` | Mail on icloud.com > Settings > Rules > Add Rule. Condition **is addressed to**, action **Move to Folder**. A rule made on icloud.com runs for every device. |
| **Apple Mail** (Mac) | `you+dxspam@icloud.com`, or `unwanted.dxmail.ai` | Mail > Settings > Rules > Add Rule. Either **any recipient contains** the address, or choose **Edit Header List**, add `List-Id`, and set **List-Id contains** `unwanted.dxmail.ai`. Action **Move Message**. |
| **Outlook** | `unwanted.dxmail.ai` | Outlook on the web > gear > Mail > Rules > Add new rule. Condition **Message header includes**, action **Move to**. The condition **To** with `you+dxspam@outlook.com` works as well. |
| **Fastmail** | `to:you+dxspam@fastmail.com OR header:"List-Id:unwanted.dxmail.ai"` | Settings > Mail rules > create a rule with the text as its search condition, **Move to** a folder. A folder named `dxspam` also receives this mail on its own. |
| **Yahoo Mail** | `List-Id contains unwanted.dxmail.ai` | Yahoo's own filters cannot match a header: make the rule in a mail program connected to the mailbox (Apple Mail, Outlook, Thunderbird). |
| **Other** | `List-Id contains unwanted.dxmail.ai` | Any rule on the `List-Id` header, moving the message to a folder. |

In Gmail, **Never send it to Spam** is not part of the steps the API returns, and it is worth ticking: without it Gmail may put some of this mail in Spam instead of under your label, where you would not look for it.

### Step 6: Check it (`mail_status`)

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_status=1&token=$TOKEN" | jq '{entitled, addresses, destinations, pending_changes, today}'
```

```json
{
  "entitled": true,
  "addresses": [
    "yourname@dxmail.ai",
    "yourname@dxmail.si",
    "yourname@dx.email"
  ],
  "destinations": [
    {
      "id": 7,
      "address": "you@gmail.com",
      "provider": "gmail",
      "verified": true,
      "live": true,
      "plus_address": true,
      "spam_subaddr": "dxspam",
      "created_at": "2026-12-04T21:13:51Z",
      "verified_at": "2026-12-04T21:32:56Z"
    }
  ],
  "pending_changes": [],
  "today": {
    "dropped": 0,
    "egress": 0,
    "egress_refused": 0,
    "forwarded": 22,
    "queued": 0,
    "tagged": 26
  }
}
```

Send a message to `yourname@dxmail.ai` from another account. It arrives in your inbox from the original sender, with `X-Dxmail-Verdict`, `X-Dxmail-Scan`, `X-Dxmail-Trace` and `X-Dxmail-Alias` in its headers, and shortly afterwards it is counted in `today.forwarded`.

### Optional: block a plus-tag (`mail_tag_deny`)

A tag you gave to a shop that now sends junk can be blocked. Mail to `yourname+shop@` is then refused.

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_tag_deny=1&token=$TOKEN&sub_action=add&tag=shop" | jq .
```

```json
{
  "denied_tags": [
    "shop"
  ],
  "local": "yourname",
  "max": 200,
  "status": "success"
}
```

`sub_action=remove` revives the tag, `sub_action=list` shows the list.

### Optional: pause forwarding (`mail_alias_pause`)

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_alias_pause=1&token=$TOKEN&paused=1" | jq .
```

```json
{
  "note": "Mail to this name is accepted and discarded until you resume. Senders are not told.",
  "paused": true,
  "status": "success"
}
```

Mail that arrives while a name is paused is gone: it is not held for later. `paused=0` resumes.

### Optional: tag the subject of unwanted mail (`mail_alias_subject_tags`)

For mail clients that cannot filter on a header (iOS Mail, mobile Outlook, some webmail). Unwanted mail then arrives with a tag at the start of its subject, like `[spam:cn]` or `[phishing:ru]`. Mail that is wanted is never changed.

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_alias_subject_tags=1&token=$TOKEN&on=1" | jq .
```

```json
{
  "alias": {
    "id": 42,
    "local": "yourname",
    "kind": "service",
    "addresses": [
      "yourname@dxmail.ai",
      "yourname@dxmail.si",
      "yourname@dx.email"
    ],
    "paused": false,
    "subject_tags": true,
    "subject_tags_default": false,
    "created_at": "2026-12-04T17:12:12Z"
  },
  "note": "Unwanted mail to this name gets a tag at the start of its subject, like [spam:cn]. Other mail is not changed.",
  "status": "success"
}
```

### Optional: change or add an inbox (`mail_destination_change`)

The first inbox goes live the moment it is verified. After that, pointing your mail somewhere else is a deliberate, slow operation, because whoever can do it receives every password reset sent to your address: the new inbox is verified with its own code, then the change waits 72 hours, and the inbox that receives your mail today is told at once with a link that cancels the change and a link that approves it right away.

```bash
# 1. add and verify the new inbox (steps 3 and 4); its verify reply says "next": "mail_destination_change"
# 2. ask for the change: replace the current inbox ...
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_destination_change=1&token=$TOKEN&new_dest_id=8" \
  --data-urlencode "confirm=you@icloud.com" | jq .

# ... or keep the current inbox and add the new one beside it
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_destination_change=1&token=$TOKEN&new_dest_id=8&mode=add" \
  --data-urlencode "confirm=you@icloud.com" | jq .
```

```json
{
  "change": {
    "id": 3,
    "mode": "replace",
    "old_dest_id": 7,
    "new_dest_id": 8,
    "requested_at": "2026-12-08T14:20:00Z",
    "effective_at": "2026-12-11T14:20:00Z"
  },
  "live": false,
  "message": "The change takes effect in 72 hours. The inbox your mail goes to now is being told, and can approve it sooner or cancel it.",
  "status": "success"
}
```

Cancel it from the account while it waits (`mail_status` lists it under `pending_changes`):

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_destination_change_cancel=1&token=$TOKEN&change_id=3" | jq .
```

```json
{
  "cancelled": true,
  "change_id": 3,
  "status": "success"
}
```

---

## Bring Your Own Domain

Names on a domain you own work like your dxmail name: `hello@example.com` and `hello+anything@example.com` forward to the account's inboxes. Only the names you add receive mail. Every other address on the domain is refused; this is not a catch-all. Up to 5 domains per account and 50 names per domain.

**Forward or relay: decide first.** It changes what you do before the MX record moves.

| | Forward (the default) | Relay |
|---|---|---|
| Use it when | The addresses on the domain are not mailboxes of their own: mail for `hello@example.com` should land in the inbox you verified (`you@gmail.com`) | The addresses are real mailboxes at a mail host (Google Workspace, Microsoft 365, Fastmail, your own server) and should stay there |
| Mail goes to | The account's inboxes (`destinations` in `mail_status`) | The domain's own mail host, for the same address. The account's inboxes are not used |
| Steps | 1, 2, 3, 4 | 1, 2, 3, then 5, and the MX record (step 4) last |
| Names to add | Every address that should receive mail | Either the same, or none: with `mail_domain_mode` `any` (catch-all) every address the host accepts receives mail, and an address the host does not know is refused to the sender |
| Answering | Through a reply address (see [Replying and Sending](#replying-and-sending-through-your-address)) | From the mailbox itself, as before |
| Subject tags | Off unless turned on | On unless turned off |

### Step 1: Add the domain (`mail_domain_add`)

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_domain_add=1&token=$TOKEN&domain=example.com" | jq .
```

If the domain is already a DNS zone on the same account (see [`import_domain`](domains.md#import_domain)), ownership is already proven and the reply says `"verified": true, "verified_by": "dns_zone"`: skip to step 3. Otherwise the reply carries the TXT record to publish:

```json
{
  "domain": {
    "id": 11,
    "domain": "example.com",
    "verified": false,
    "mode": "explicit",
    "effective_mode": "explicit",
    "delivery": "forward",
    "relay_mx": "",
    "relay_plus_address": true,
    "prior_mx": [
      "aspmx.l.google.com",
      "alt1.aspmx.l.google.com"
    ],
    "setup": {
      "mx": "5 tensor1.dx.email"
    },
    "verify_record": {
      "name": "_dxmail-verify.example.com",
      "type": "TXT",
      "value": "dxmail-verify=0123456789abcdef0123456789abcdef"
    },
    "aliases": [],
    "aliases_max": 50,
    "created_at": "2026-12-08T14:20:00Z"
  },
  "message": "Publish the TXT record, then verify. DNS changes can take a while to show.",
  "status": "success",
  "verified": false,
  "verify_record": {
    "name": "_dxmail-verify.example.com",
    "type": "TXT",
    "value": "dxmail-verify=0123456789abcdef0123456789abcdef"
  }
}
```

Calling `mail_domain_add` again returns the same record. A domain that is not verified within 7 days is dropped from the account.

### Step 2: Publish the TXT record and verify (`mail_domain_verify`)

At your DNS provider, create the TXT record exactly as `verify_record` gives it, then:

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_domain_verify=1&token=$TOKEN&domain_id=11" | jq '{verified, verified_by, message}'
```

```json
{
  "verified": true,
  "verified_by": "txt",
  "message": "Verified. Add the names that should receive mail."
}
```

Until the record is visible the answer is HTTP 409 `txt_not_found` (the record is repeated under `details.verify_record`). Try again in a few minutes.

### Step 3: Add the names (`mail_alias_add`)

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_alias_add=1&token=$TOKEN&domain_id=11&local=hello" | jq .
```

```json
{
  "address": "hello@example.com",
  "alias": {
    "id": 43,
    "local": "hello",
    "kind": "customer",
    "domain_id": 11,
    "domain": "example.com",
    "addresses": [
      "hello@example.com"
    ],
    "paused": false,
    "subject_tags": false,
    "subject_tags_default": false,
    "created_at": "2026-12-08T14:25:00Z"
  },
  "live_destinations": 1,
  "plus_hint": "Add +anything after the name for a disposable address.",
  "status": "success"
}
```

Repeat for each name. On your own domain any name that fits the naming rule may be used, the reserved words included (`postmaster@`, `admin@` and `info@` are yours to make). Every name of the account forwards to the same inboxes.

### Step 4: Point the MX at dxmail

If the domain will use relay delivery (step 5), do step 5 first and change the MX last.

From the moment the MX record changes, mail to an address that is not a name is refused, so add every name first (step 3).

Replace the domain's MX records with one record (the value is `setup.mx` of the domain object):

```
example.com.   MX   5 tensor1.dx.email.
```

Remove the old MX records: a sender may use any of them, and mail that goes to the old host is not scanned. If the zone is hosted on doxx.net DNS, see [`create_dns_record`](dns-records.md) (`type=MX`, `content=tensor1.dx.email.`, `prio=5`).

A domain set up earlier may have `5 mail.dxmail.ai` as its MX record. That name is the same host and keeps working; `tensor1.dx.email` is the one to publish from now on. If the domain has an MTA-STS policy, add `tensor1.dx.email` to its `mx:` lines before changing the record (step 5, point 3).

In forward delivery none of the account's inboxes may be at the same domain (the mail would come straight back): `mail_domain_add` answers HTTP 409 `destination_on_domain` when one is.

### Step 5 (optional): Relay to the domain's own mail host (`mail_domain_delivery`)

A domain hosted at Google Workspace, Microsoft 365, Fastmail or your own server does not need forwarding to a second address. With **relay** delivery the domain stays at its mail host, its MX points at dxmail, and dxmail delivers each scanned message to that host for the same address. Nothing changes for the people on the domain: they read and answer mail where they always did.

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_domain_delivery=1&token=$TOKEN&domain_id=11&delivery=relay&relay_mx=aspmx.l.google.com" | jq .
```

```json
{
  "delivery": "relay",
  "domain": {
    "id": 11,
    "domain": "example.com",
    "verified": true,
    "verified_at": "2026-12-08T14:22:00Z",
    "mode": "explicit",
    "effective_mode": "explicit",
    "delivery": "relay",
    "relay_mx": "aspmx.l.google.com",
    "relay_plus_address": true,
    "prior_mx": [
      "aspmx.l.google.com",
      "alt1.aspmx.l.google.com"
    ],
    "setup": {
      "mx": "5 tensor1.dx.email",
      "allowlist": "2602:f5c1:200::/40",
      "provider": "google",
      "instructions": "google_inbound_gateway"
    },
    "aliases": [],
    "aliases_max": 50,
    "created_at": "2026-12-08T14:20:00Z"
  },
  "message": "Mail for this domain is delivered to aspmx.l.google.com for the same address. Allow dxmail as an inbound gateway there, then point the domain's MX at tensor1.dx.email.",
  "relay_mx": "aspmx.l.google.com",
  "relay_mx_suggested": false,
  "relay_plus_address": true,
  "status": "success",
  "verified": true
}
```

`relay_mx` is the public name of the host that holds the domain's mailboxes: `aspmx.l.google.com` for Google Workspace, `<tenant>.mail.protection.outlook.com` for Microsoft 365, `in1-smtp.messagingengine.com` for Fastmail. When it is left out, the host the domain already has is used, or else the domain's first MX host from when it was added (`prior_mx`; the reply then says `"relay_mx_suggested": true`).

Do the steps in this order, so no mail is judged as spoofed on the way:

1. Decide who receives mail. Either add a name (`mail_alias_add`) for **every** address at the host that should receive mail (only those pass; mail to any other address on the domain is refused), or make the domain a **catch-all** with `mail_domain_mode=1&domain_id=11&mode=any`: then every address the host accepts receives mail and nothing needs adding. In catch-all mode dxmail asks the host at RCPT time whether the address exists, so an unknown address is refused to the sender exactly as the host itself would refuse it, and nothing is scanned or bounced for it. A whole Google Workspace or Microsoft 365 domain, groups and aliases included, goes behind dxmail with the one call.
2. Tell the mail host that dxmail is its inbound gateway, by allow-listing the dxmail delivery block **`2602:f5c1:200::/40`**. dxmail delivers to Google and Microsoft over IPv6 from this block only, so this one line is the whole allow-list, and it covers mail sites added later.
3. If the domain publishes an MTA-STS policy (`_mta-sts.<domain>` TXT and `https://mta-sts.<domain>/.well-known/mta-sts.txt`), change its `mx:` lines to `tensor1.dx.email` and bump the `id` in the TXT record **before** the MX moves. The `mx:` list names the hosts allowed to receive the domain's mail, nothing else; a policy in `enforce` mode that still names only the old host makes Gmail and Outlook refuse to deliver to dxmail for up to its `max_age`. Listing both hosts while the MX moves is fine.
4. Set the MX record to `5 tensor1.dx.email` (step 4 above).

**Google Workspace** (`setup.instructions` = `google_inbound_gateway`)

1. In the Google Admin console, open Apps, Google Workspace, Gmail, then Spam, phishing and malware.
2. Under **Inbound gateway**, turn it on and add `2602:f5c1:200::/40` to the gateway addresses.
3. Tick **Require TLS for connections from the gateway**. Leave **Reject all mail not from gateway IPs** off.
4. Under **Message Tagging**, tick **Message is considered spam if the following header regexp matches** and enter exactly:

   ```
   ^X-Dxmail-Verdict: (spam|scam|phishing|malware|flood)$
   ```

   Select **Message is spam if regexp matches**. Google matches the regexp against the whole header line, name included, so the header name is part of the pattern. Gmail then files everything dxmail judged unwanted in the Spam folder itself, with its normal "Report not spam" path, and no filter, plus address or subject tag is needed; you may turn subject tags off per name with `mail_alias_subject_tags`. Leave **Disable Gmail spam evaluation on mail from this gateway** off: Gmail keeps its own filtering as a second opinion. (A sender cannot forge this: dxmail removes every `X-Dxmail-*` header it receives before adding its own.)
5. Save, then set the MX record of the domain to `5 tensor1.dx.email`.

**Microsoft 365** (`setup.instructions` = `microsoft_connector`)

1. In the Exchange admin center, open Mail flow, then Connectors, and add a connector from a partner organization to Microsoft 365.
2. Identify the partner by its address range, and enter `2602:f5c1:200::/40`.
3. In the Microsoft Defender portal, turn on Enhanced Filtering for Connectors for that connector, skipping `2602:f5c1:200::/40`.
4. Save, then set the MX record of the domain to `5 tensor1.dx.email`.

**Any other host** (`setup.instructions` = `generic`)

1. Set the MX record of the domain to `5 tensor1.dx.email`.
2. dxmail delivers each message to the relay host, for the same address.
3. If that host filters by where mail comes from, allow `2602:f5c1:200::/40`.

Notes on relay:

- Unwanted mail is delivered to `name+dxspam@example.com` when the host accepts plus addresses (the default). Pass `plus_address=0` if it does not; unwanted mail then goes to the address as written, with the `List-Id` header only.
- Subject tags are on by default for names on a relay domain (`subject_tags_default: true`), since the host has declared dxmail its gateway. Turn them off per name with `mail_alias_subject_tags`.
- `delivery=forward` goes back to forwarding to the account's inboxes. `relay_mx` is kept for a later switch.
- Your `name@dxmail.ai` address is always forward.

---

## Replying and Sending Through Your Address

You can write to anyone as your dxmail address without giving out the inbox behind it. There is no password, no SMTP server to configure, nothing to switch on and no API call that sends mail: the person writes an ordinary message in the inbox their mail is forwarded to (a destination with `live: true`), addressed to a **reply address** on their own name, and dxmail sends the message on.

```
<alias>+<local>=<domain>@<alias-domain>
```

Worked example. Your name is `yourname`, your verified inbox is `you@gmail.com`, and you want to write to `sam@example.org`:

| | |
|---|---|
| You send, from `you@gmail.com`, to | `yourname+sam=example.org@dxmail.ai` |
| Sam receives a message from | `yourname@dxmail.ai` (with the display name you wrote under) |
| Sam replies to | `yourname@dxmail.ai`, which is forwarded to `you@gmail.com` like any mail |

The correspondent's address goes between the `+` and the `@`, with its own `@` written as `=`. The part before the `@` may be 64 characters at most, and the correspondent's local part cannot contain a `+`.

Reading the form: `<alias>` is your name (the `local` field of your alias object) and `<alias-domain>` its domain. `<local>` and `<domain>` are the two halves of the **other person's** address, not yours.

What goes wrong, and what happens then:

| Mistake | Result |
|---------|--------|
| Writing to `sam@example.org` directly | An ordinary message from `you@gmail.com`. dxmail never sees it, and Sam sees your inbox address |
| Sending from an address that is not exactly a `live` destination of the account: another mailbox, a verified inbox that is not in use yet, or a different spelling of the same mailbox (a second address of the account, a plus-tag, dots added or left out). Only letter case is ignored | Not outbound. It is treated as mail to `yourname+sam=example.org@` and forwarded to your inbox |
| Swapping the halves, so that your own name or a dxmail domain sits where the correspondent goes (`yourname+yourname=dxmail.ai@...`) | Refused: the part after the `=` must be the other person's mail domain |
| A second reply address in the same message | Refused (`452`): one correspondent per message, send the others separately |
| A plain address in `To` or `Cc` beside the reply address | Your own mail host delivers to that address directly, showing your inbox address. dxmail sends only to the correspondent in the reply address and drops `Cc` from that copy |
| Using a name on a relay domain | Relay names do not send this way. Answer from the mailbox at the mail host |

**Reply just works.** Every message dxmail forwards to you carries `Reply-To: <alias>+<sender-local>=<sender-domain>@<alias-domain>` (unless the original had a Reply-To of its own, or its signature forbids adding one), so pressing Reply in your inbox already writes to the right reply address.

**What makes a message outbound.** dxmail treats a message to a reply address as yours to send only when it comes from an inbox verified on your account (both the envelope sender and the `From:` address) and passes DMARC for that inbox's domain. Anything else sent to such an address is ordinary mail to a plus-tag and is forwarded to you: a stranger who guesses a reply address gains nothing.

**What goes out.** From `<alias>@<alias-domain>` with your display name, to the one correspondent in the reply address (one recipient per message; `Cc` is dropped), signed by the alias domain. The headers of your own mail host, your inbox address and the envelope sender never leave. The body goes as you wrote it, quoted text included. Bounces come back to your inbox through the normal forward.

**Every outbound message is judged, and refused if it is unwanted.** The same scanning that reads inbound mail reads each message before it is sent. A message judged spam, scam, phishing or malware is not sent: your mail host gets `550 5.7.1 message refused by policy` and shows you a bounce, and the account takes a **strike**. Mail to someone who has never written to you (first contact) is judged more strictly than a reply.

**Limits** (per account; the numbers in effect are in `mail_egress_status`):

| Limit | Default | Over the limit |
|-------|---------|----------------|
| First contact (the correspondent has never written to you) | 5 per day, 2 per hour | `550 5.7.1 first-contact limit reached for today`, or `451 4.7.1 rate limit, retry later` for the hourly limit |
| Replies | 100 per day | `451 4.7.1 rate limit, retry later` |
| Replies to one correspondent | 20 per day | `451 4.7.1 rate limit, retry later` |

Once a stranger answers you, the conversation counts as replies.

**Strikes and lock.** Three strikes inside 30 days, or one message carrying malware, lock sending for the account. While locked, outbound messages are answered `550 5.7.1 outbound disabled for this account`. Receiving is never affected: mail to your addresses keeps being forwarded. A lock is cleared by support after review (support@doxx.net). The strikes stay on the record for their 30 days, so an account unlocked with three of them is locked again by its next refused message.

**Plan.** Sending is part of paid plans and follows the plan: `enabled` in `mail_egress_status`. Without it a message to a reply address from your inbox is answered `550 5.7.1 outbound is not enabled for this account`. Each message sent is counted (`egress` in `mail_stats`).

**Scope.** Your dxmail name on `dxmail.ai`, `dxmail.si` and `dx.email`, and names on your own domains in forward delivery. The reply address is built on the bare name, not on a plus-tag. Domains in relay delivery do not use it: their users answer from their own mail host.

Check where you stand:

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_egress_status=1&token=$TOKEN" | jq .
```

```json
{
  "status": "success",
  "enabled": true,
  "locked": false,
  "locked_reason": null,
  "locked_at": null,
  "strikes_30d": 0,
  "limits": {
    "first_contact_per_day": 5,
    "first_contact_per_hour": 2,
    "replies_per_day": 100,
    "per_correspondent_per_day": 20
  },
  "today": {
    "egress": 0,
    "egress_refused": 0
  },
  "reply_address_format": "<alias>+<local>=<domain>@<alias-domain>",
  "how_it_works": "Write from an inbox you verified to <alias>+<local>=<domain>@<alias-domain> and the message is sent to <local>@<domain> as <alias>@<alias-domain>: every message is scanned, messages to someone who has never written to you are limited per day, and three refused messages in 30 days (or one carrying malware) lock sending until support reviews it."
}
```

---

## What dxmail Puts on the Wire

A forwarded message is the original message. The sender, the recipients, the date, the body and the attachments are not edited, and the sender's DKIM signature stays valid (the one exception is the subject tag, below). dxmail adds headers at the top:

| Header | Value | Notes |
|--------|-------|-------|
| `X-Dxmail-Verdict` | `ham`, `bulk`, `spam`, `scam`, `phishing`, `malware`, `unscannable`, `flood` | The class only. Scores, model names and reasons never leave the mail servers. |
| `X-Dxmail-Scan` | `full`, or `partial; reason=<token>` | `partial` means part of the scan did not run. Reasons: `encrypted`, `judge`, `ocr`, `attachments`, `deadline`, `untrained`, `history`. |
| `X-Dxmail-Trace` | `dx-` and 16 letters and digits | The ID of this delivery. Quote it to support. |
| `X-Dxmail-Alias` | `yourname+shop@dxmail.ai` | The address the message was sent to, with its plus-tag, so your inbox can filter on it. |
| `X-Forwarded-To`, `X-Forwarded-For` | your inbox; your dxmail address and your inbox | The headers mailbox providers expect from a forwarder. |
| `List-Id` | `<unwanted.dxmail.ai>` | Only on mail judged unwanted, and only when the original has no `List-Id`. |
| `Reply-To` | `<alias>+<sender-local>=<sender-domain>@<alias-domain>` | Only when the account can send, the original has no `Reply-To`, and delivery is forward. See [Replying and Sending](#replying-and-sending-through-your-address). |
| `Feedback-ID` | `<class>:<mode>:<pool>:dxmail` | Only when the original has none. |
| `Authentication-Results`, ARC seal, `DKIM-Signature` | | dxmail's own checks of the inbound message, and its signature over the headers it added. |

A header is never added when that would break a passing signature of the original message.

**The `+dxspam` address.** Mail judged unwanted (`spam`, `scam`, `phishing`, `flood`; `malware` when the message is a lure and not the payload itself; `unscannable` unless the sender is authenticated and known) is delivered to `you+dxspam@your-provider` instead of `you@your-provider` when the inbox accepts plus addresses (`plus_address` and `spam_subaddr` of the destination in `mail_status`; on by default for Gmail, iCloud, Outlook and Fastmail). It also leaves from a separate sending pool, so its reputation never touches the pool that carries your wanted mail. An inbox that does not take plus addresses gets it at the plain address, with the `List-Id` only.

**Subject tags.** Off by default for a name whose mail is forwarded, on by default for a name on a relay domain; one switch per name (`mail_alias_subject_tags`). When on, the subject of mail judged unwanted is prefixed:

```
Subject: [spam:cn] Cheap watches
Subject: [phishing:ru] Your account is suspended
Subject: [suspicious] Invoice
```

The tag is the class (`spam`, `scam`, `phishing`, `malware`), or `suspicious` when the judges did not agree. The suffix is the two-letter country of the network that handed the message to dxmail (the last hop, not the author), left out when it is not known. Wanted mail and bulk mail are never tagged, and a subject is never tagged twice. This is the one change dxmail makes to a header of the original, and it is only made to mail it judged unwanted.

**What is not forwarded.** A message carrying a malicious attachment is not forwarded, and mail to a paused name is accepted and discarded. `dropped` in `mail_stats` counts the messages that were not forwarded. Mail to an address that does not exist (an unknown name, a blocked plus-tag, a removed name) is refused to the sender.

## Allowing and Blocking Senders

dxmail keeps no list of senders, allowed or blocked, for any account: a list of who you correspond with is personal data, and the verdict is made from the message and from what your own mailbox does. So there is no call that whitelists or blacklists an address. What there is:

| You want | Do this |
|----------|---------|
| Never see mail from one sender or domain again | Block it in your own mailbox (Gmail: Block sender; Outlook: Blocked senders; iCloud: Block). dxmail still scans and forwards it; your mailbox drops it. For a plus-tag you gave out (`you+shop@`), `mail_tag_deny` refuses it at the door instead |
| A sender keeps landing in Spam or with a tag although you want it | Mark it **Not spam** in your mailbox. Gmail and Outlook then stop filing that sender as spam even when dxmail tagged it. On a relay domain (Google Workspace), the **Not spam** click is also the correction signal the operator's daily review reads; nothing to forward anywhere |
| A sender you have never written to is treated as a first contact | Reply to it once from a `live` inbox (forward mode) or from the mailbox itself (relay): a sender you answered is a correspondent from then on (`REPLIED` in the judge's view), learned from your behaviour, never typed |
| Disagreed verdicts should be flagged, not junked | For the whole domain (relay): `mail_domain_delivery` with `suspicious=warn`. For one address, yours or one name on your domain: `mail_alias_suspicious` with `on=warn`. For your own address on a domain somebody else manages: `mail_address_claim` first, then `mail_alias_suspicious` with its `alias_id`. Mail the two judges disagreed on then stays in the inbox with the `[suspicious:cc]` subject tag; agreed spam, scam and phishing are still filed |
| Mail from a list or group at your own domain is judged as the group | Nothing to do: dxmail reads the list's `X-Original-Sender` and judges the original author (Google Groups), from Dec 10 2026 |
| A message was wrongly judged and you want it fixed for everyone | `mail_feedback` with the message's `X-Dxmail-Trace` id and `not_spam` or `is_spam`: by default nothing of the message leaves your mailbox; the operators review it by trace id and fix the judge, not a list. If you want them to see exactly what the judge saw, hand the message over in the same call (`message`, or `headers` and `body`): sealed, 30 days, then deleted |

Gmail only: a filter with **Never send it to Spam** on `from:sender` overrides both Gmail's and dxmail's verdict for that sender, which is the closest thing to a whitelist, and it lives in your mailbox, not on doxx.net.

## What dxmail Never Stores

- **No mail.** dxmail is not a mailbox. A message is passed to your inbox while the sender is still connected. A message your inbox cannot take at that moment waits in a retry queue and is removed when it is delivered or the retries run out. Delivered mail is not stored: there is no copy, no archive and no sent folder.
- **No inbox address in the clear.** The address of your inbox is stored encrypted, and looked up by a keyed hash. A server that does not hold the key serves no mail verb but `mail_catalog` (HTTP 409 `mail_unavailable`) rather than store an address readable.
- **Hashes only for secrets.** A verification code and the cancel and approve link tokens are kept as hashes; the readable value exists, encrypted, only until the mail that carries it has been sent. The TXT value that proves a domain is derived when it is shown, and only its hash is stored. The "not me" list holds keyed hashes of addresses, not addresses.
- **Hashes only for senders.** What dxmail remembers about who writes to you, to tell a known correspondent from a stranger, is kept as hashes, never as addresses.
- **Counts only.** `mail_stats` is six numbers per day. Nothing about senders, subjects or content is kept with them.
- **The verdict stays short.** Only the class of a message is written into its headers. Scores and reasons are not exposed, in headers or in this API.

---

## Reference

All verbs are `POST https://config.doxx.net/v1/` with `application/x-www-form-urlencoded` parameters, selected by `verb=1`. Values that contain `+` or `&` (an email address with a plus-tag, for example) must be URL-encoded: use curl's `--data-urlencode`.

Response samples of `mail_catalog`, `mail_status`, `mail_alias_list`, `mail_domain_list`, `mail_filter_recipe` and `mail_egress_status` were captured from the live API on December 8, 2026, with names, addresses and IDs replaced. Samples of the verbs that change something are written from the server's response code.

**Common errors.** Every mail verb can answer these, so the per-verb tables do not repeat them. Every refusal except the 401 carries an `error_code`; branch on that, not on the message. See [Error Codes](#error-codes) for the response shapes.

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 401 | (none) | `Missing or invalid authentication` | Bad or missing token |
| 403 | `insufficient_role` | `This action requires mail manager privileges. Your token has read-only access.` | The token's role is below the verb's minimum |
| 403 | `plan_required` | `Your doxx.net plan does not support this feature. Please visit https://app.doxx.net/ops/account/subscription to review your plan.` | The verb needs the mail feature and the plan does not include it |
| 409 | `mail_unavailable` | `Email forwarding is not available yet.` | This server cannot serve mail verbs right now (every verb but `mail_catalog`) |
| 500 | `database_error` | `Database error` | A server fault. Retry, or use a regional endpoint |

**Objects** that several verbs return:

The **alias** object (one name of the account):

| Field | Type | Description |
|-------|------|-------------|
| `id` | int | The `alias_id` of the name |
| `local` | string | The name, the part before the `@` |
| `kind` | string | `service` (the dxmail name) or `customer` (a name on one of your domains) |
| `domain_id`, `domain` | int, string | The domain of a `customer` name. Absent for the dxmail name |
| `addresses` | array | Every address of the name |
| `paused` | bool | Mail to the name is accepted and discarded |
| `subject_tags` | bool | Subject tags are on for the name now |
| `subject_tags_default` | bool | What applies while you have made no choice: `true` for a name on a relay domain |
| `created_at` | string | RFC 3339 |

The **domain** object (one of your own domains):

| Field | Type | Description |
|-------|------|-------------|
| `id` | int | The `domain_id` |
| `domain` | string | The domain |
| `verified`, `verified_at` | bool, string | Whether ownership is proven, and when |
| `mode` | string | Which addresses receive mail, as chosen: `explicit`, `pattern`, `any` |
| `effective_mode` | string | What is in effect: always `explicit` today |
| `pattern` | string | With `mode=pattern` only |
| `delivery` | string | `forward` (to the account's inboxes) or `relay` (to the domain's own mail host) |
| `relay_mx` | string | The domain's own mail host. Kept while delivery is `forward` |
| `relay_plus_address` | bool | That host accepts `name+tag@` addresses |
| `prior_mx` | array | The domain's MX hosts when it was added |
| `setup` | object | What to set up: `mx` (the MX record to publish), and for relay `allowlist` (the address block to allow at the mail host), `provider` (`google`, `microsoft`, `fastmail`, `other`) and `instructions` (`google_inbound_gateway`, `microsoft_connector`, `generic`) |
| `verify_record` | object | While unverified: the TXT record to publish, `{name, type, value}` |
| `aliases` | array | The names on the domain (alias objects) |
| `aliases_max` | int | Names allowed per domain |
| `created_at` | string | RFC 3339 |

The **recipe** object (the filter for one inbox):

| Field | Type | Description |
|-------|------|-------------|
| `provider` | string | `gmail`, `icloud`, `outlook`, `yahoo`, `fastmail`, `other` |
| `title` | string | The provider's name for display |
| `filter` | string | The text to paste |
| `steps` | array | What to do, in order |
| `note` | string | One more sentence where a provider needs it |
| `spam_address` | string | Where unwanted mail is addressed, when the inbox takes plus addresses |
| `list_id` | string | The `List-Id` every unwanted message carries: `unwanted.dxmail.ai` |

---

## `mail_catalog`

What dxmail offers before anything is set up: the service domains a name is issued on, the naming rule, the reserved words, the limits, and the filter recipe for each mailbox provider.

Role: any. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_catalog=1&token=$TOKEN" | jq 'del(.recipes, .reserved)'
```

### Response

```json
{
  "customer_domains": {
    "aliases_per_domain": 50,
    "max": 5,
    "modes": [
      "explicit"
    ],
    "verify_record": "_dxmail-verify"
  },
  "domains": [
    "dxmail.ai",
    "dxmail.si",
    "dx.email"
  ],
  "limits": {
    "code_attempts": 3,
    "code_digits": 6,
    "code_life_minutes": 15,
    "codes_per_address_per_day": 3,
    "codes_per_day": 5,
    "codes_per_minute": 1,
    "denied_tags": 200,
    "destination_address_length": 254,
    "destination_change_hours": 72,
    "destinations": 2,
    "max_message_bytes": 26214400,
    "names": 1,
    "unverified_per_30_days": 10
  },
  "list_id": "unwanted.dxmail.ai",
  "naming": {
    "max": 40,
    "min": 3,
    "pattern": "^[a-z0-9][a-z0-9._-]{1,38}[a-z0-9]$",
    "rules": [
      "3 to 40 characters: letters a to z, digits, and . _ - between them.",
      "Starts and ends with a letter or a digit.",
      "No two separators in a row.",
      "Separators and look-alike characters do not make a new name: j.smith, jsmith and jsm1th are one name."
    ],
    "separators": "._-",
    "too_close": "That name is too close to one that is taken or reserved."
  },
  "plus_hint": "Add +anything after your name for a disposable address.",
  "providers": [
    "gmail",
    "icloud",
    "outlook",
    "yahoo",
    "fastmail",
    "other"
  ],
  "spam_subaddr": "dxspam",
  "status": "success"
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `domains` | array | The service domains. A name is issued on all of them at once |
| `customer_domains` | object | Limits for your own domains: `max` per account, `aliases_per_domain`, the label of the TXT record (`verify_record`), and the `modes` available |
| `naming` | object | The naming rule: `pattern` (a regular expression), `min`, `max`, `separators`, `rules` (the same in sentences) and `too_close` (the one sentence every taken or reserved name is refused with) |
| `reserved` | array | The words nobody is issued on the service domains (80 today: `postmaster`, `abuse`, `admin`, `support`, `security`, `noreply`, `www`, `dxmail`, `doxx`, ...). A look-alike of one (`adm1n`, `p.ostmaster`) is reserved too, and `doxx` and `dxmail` are refused anywhere inside a name |
| `providers` | array | The values `mail_filter_recipe` takes for `provider` |
| `recipes` | object | One sample recipe object per provider, against a placeholder inbox (`you@gmail.com`) |
| `limits` | object | The numbers under [Plans, Roles and Limits](#plans-roles-and-limits) |
| `list_id` | string | The `List-Id` of unwanted mail |
| `spam_subaddr` | string | The plus-tag unwanted mail is addressed to |
| `plus_hint` | string | One sentence to show the person |

---

## `mail_setup`

Picks the account's one forwarding name. The name is issued on every service domain at once (`name@dxmail.ai`, `name@dxmail.si` and `name@dx.email`) and `name+anything@` works without creating anything. A name that is reserved, taken, or too close to one that is (separators removed, look-alike characters folded) is refused with one sentence.

Role: `mail-manager`. Plan: required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `local` | Yes | The name, the part before the `@`: 3 to 40 characters `a-z 0-9 . _ -`, starting and ending with a letter or digit, no two separators in a row. Upper case is lowered |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_setup=1&token=$TOKEN&local=yourname" | jq .
```

### Response

```json
{
  "addresses": [
    "yourname@dxmail.ai",
    "yourname@dxmail.si",
    "yourname@dx.email"
  ],
  "alias": {
    "id": 42,
    "local": "yourname",
    "paused": false
  },
  "live_destinations": 0,
  "plus_hint": "Add +anything after your name for a disposable address.",
  "status": "success"
}
```

`live_destinations` is the number of inboxes the name forwards to already: 0 for a new account, 1 or 2 when inboxes were verified before the name was picked.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_name` | `Names are 3 to 40 characters: letters and digits, with . _ or - between them.` | The name does not fit the naming rule |
| 400 | `invalid_name` | `Names cannot have two separators in a row.` | `a..b`, `a.-b` |
| 409 | `name_unavailable` | `That name is too close to one that is taken or reserved.` | Reserved, taken, or a look-alike of either. The reply never says which |
| 409 | `already_set_up` | `This account already has its name: yourname.` | One name per account. `details.local` and `details.addresses` carry it |
| 409 | `mail_unavailable` | `Email forwarding is not available yet.` | No service domain is live |

---

## `mail_status`

The whole state of the account's mail in one answer: the name and its addresses, each destination inbox with whether it is verified and whether mail goes there now, destination changes that are waiting out their 72 hours, and today's counts. Call it before and after every change.

Role: any. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_status=1&token=$TOKEN" | jq .
```

### Response

An account with its dxmail name, one domain of its own with two names on it, and one inbox:

```json
{
  "addresses": [
    "yourname@dxmail.ai",
    "yourname@dxmail.si",
    "yourname@dx.email"
  ],
  "alias": {
    "created_at": "2026-12-04T17:12:12Z",
    "denied_tags": 0,
    "id": 42,
    "local": "yourname",
    "paused": false,
    "subject_tags": true,
    "subject_tags_default": false
  },
  "aliases": [
    {
      "id": 42,
      "local": "yourname",
      "kind": "service",
      "addresses": [
        "yourname@dxmail.ai",
        "yourname@dxmail.si",
        "yourname@dx.email"
      ],
      "paused": false,
      "subject_tags": true,
      "subject_tags_default": false,
      "created_at": "2026-12-04T17:12:12Z"
    },
    {
      "id": 43,
      "local": "hello",
      "kind": "customer",
      "domain_id": 11,
      "domain": "example.com",
      "addresses": [
        "hello@example.com"
      ],
      "paused": false,
      "subject_tags": true,
      "subject_tags_default": false,
      "created_at": "2026-12-04T21:40:33Z"
    },
    {
      "id": 44,
      "local": "postmaster",
      "kind": "customer",
      "domain_id": 11,
      "domain": "example.com",
      "addresses": [
        "postmaster@example.com"
      ],
      "paused": false,
      "subject_tags": false,
      "subject_tags_default": false,
      "created_at": "2026-12-04T21:57:00Z"
    }
  ],
  "customer_domains": [
    {
      "id": 11,
      "domain": "example.com",
      "verified": true,
      "verified_at": "2026-12-04T21:40:24Z",
      "mode": "explicit",
      "effective_mode": "explicit",
      "delivery": "forward",
      "relay_mx": "aspmx.l.google.com",
      "relay_plus_address": true,
      "prior_mx": [],
      "setup": {
        "mx": "5 tensor1.dx.email"
      },
      "aliases": [
        {
          "id": 43,
          "local": "hello",
          "kind": "customer",
          "domain_id": 11,
          "domain": "example.com",
          "addresses": [
            "hello@example.com"
          ],
          "paused": false,
          "subject_tags": true,
          "subject_tags_default": false,
          "created_at": "2026-12-04T21:40:33Z"
        },
        {
          "id": 44,
          "local": "postmaster",
          "kind": "customer",
          "domain_id": 11,
          "domain": "example.com",
          "addresses": [
            "postmaster@example.com"
          ],
          "paused": false,
          "subject_tags": false,
          "subject_tags_default": false,
          "created_at": "2026-12-04T21:57:00Z"
        }
      ],
      "aliases_max": 50,
      "created_at": "2026-12-04T21:40:24Z"
    }
  ],
  "destinations": [
    {
      "id": 7,
      "address": "you@gmail.com",
      "provider": "gmail",
      "verified": true,
      "live": true,
      "plus_address": true,
      "spam_subaddr": "dxspam",
      "created_at": "2026-12-04T21:13:51Z",
      "verified_at": "2026-12-04T21:32:56Z"
    }
  ],
  "domains": [
    "dxmail.ai",
    "dxmail.si",
    "dx.email"
  ],
  "egress": {
    "enabled": true,
    "locked": false,
    "locked_reason": null,
    "locked_at": null,
    "strikes_30d": 0,
    "limits": {
      "first_contact_per_day": 5,
      "first_contact_per_hour": 2,
      "replies_per_day": 100,
      "per_correspondent_per_day": 20
    },
    "today": {
      "egress": 0,
      "egress_refused": 0
    },
    "reply_address_format": "<alias>+<local>=<domain>@<alias-domain>",
    "how_it_works": "Write from an inbox you verified to <alias>+<local>=<domain>@<alias-domain> and the message is sent to <local>@<domain> as <alias>@<alias-domain>: every message is scanned, messages to someone who has never written to you are limited per day, and three refused messages in 30 days (or one carrying malware) lock sending until support reviews it."
  },
  "entitled": true,
  "limits": {
    "mail_customer_domains": {
      "used": 1,
      "max": 5
    },
    "mail_destinations": {
      "used": 1,
      "max": 2
    }
  },
  "pending_changes": [],
  "status": "success",
  "today": {
    "dropped": 0,
    "egress": 0,
    "egress_refused": 0,
    "forwarded": 22,
    "queued": 0,
    "tagged": 26
  }
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `entitled` | bool | The plan includes email forwarding |
| `alias` | object or null | The dxmail name: `id`, `local`, `paused`, `created_at`, `denied_tags` (how many plus-tags are blocked), `subject_tags`, `subject_tags_default`. `null` before `mail_setup` |
| `addresses` | array | The dxmail name on every service domain. Empty before `mail_setup` |
| `aliases` | array | Every name of the account as alias objects, the dxmail name first |
| `customer_domains` | array | The account's own domains as domain objects, each with its names |
| `domains` | array | The service domains |
| `destinations` | array | The account's inboxes (below) |
| `pending_changes` | array | Destination changes that have not taken effect: `id`, `mode` (`replace` or `add`), `old_dest_id` (replace only), `new_dest_id`, `requested_at`, `effective_at` |
| `today` | object | Today's counts (UTC): see [`mail_stats`](#mail_stats) |
| `egress` | object | The [`mail_egress_status`](#mail_egress_status) object |
| `limits` | object | `mail_destinations` and `mail_customer_domains`, each `{used, max}` |

Each entry of `destinations`:

| Field | Type | Description |
|-------|------|-------------|
| `id` | int | The `dest_id` |
| `address` | string | The inbox |
| `provider` | string | `gmail`, `icloud`, `outlook`, `yahoo`, `fastmail`, `other`. A custom domain hosted at one of them is recognised at the first delivery |
| `verified` | bool | The code that was mailed to it was entered |
| `live` | bool | Mail is forwarded here now |
| `plus_address` | bool | The inbox accepts `you+tag@` addresses, so unwanted mail is addressed to `you+<spam_subaddr>@` there. Not the `plus_address` parameter of `mail_domain_delivery`, which is about a relay host |
| `spam_subaddr` | string | The plus-tag used for that: `dxspam` |
| `created_at` | string | RFC 3339 |
| `verified_at` | string | When it was verified. Present once verified |
| `code_expires_at` | string | When the code that was mailed runs out. Present while unverified |

---

## `mail_alias_list`

Every name of the account with its addresses: the dxmail name (kind `service`) and the names on the account's own domains (kind `customer`).

Role: any. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_alias_list=1&token=$TOKEN" | jq .
```

### Response

```json
{
  "aliases": [
    {
      "id": 42,
      "local": "yourname",
      "kind": "service",
      "addresses": [
        "yourname@dxmail.ai",
        "yourname@dxmail.si",
        "yourname@dx.email"
      ],
      "paused": false,
      "subject_tags": true,
      "subject_tags_default": false,
      "created_at": "2026-12-04T17:12:12Z"
    },
    {
      "id": 43,
      "local": "hello",
      "kind": "customer",
      "domain_id": 11,
      "domain": "example.com",
      "addresses": [
        "hello@example.com"
      ],
      "paused": false,
      "subject_tags": true,
      "subject_tags_default": false,
      "created_at": "2026-12-04T21:40:33Z"
    }
  ],
  "status": "success"
}
```

---

## `mail_alias_pause`

Pauses or resumes forwarding for one of the account's names. While paused, mail is accepted and discarded; senders are not told.

Role: `net-admin` or `mail-manager`. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `paused` | Yes | `1` to pause, `0` to resume |
| `alias_id` | No | One of the account's names. Default: the dxmail name |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_alias_pause=1&token=$TOKEN&paused=1" | jq .
```

### Response

```json
{
  "note": "Mail to this name is accepted and discarded until you resume. Senders are not told.",
  "paused": true,
  "status": "success"
}
```

With `paused=0` the note reads `Mail is forwarded again within a few seconds.`

### Side Effects

The mail servers pick the change up within a few seconds.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_paused` | `paused must be 0 or 1` | Missing or other value |
| 404 | `no_alias` | `This account has no name yet.` | No `alias_id` given and no dxmail name: `mail_setup` first |
| 404 | `not_found` | `That name is not on this account.` | `alias_id` is not one of the account's names |

---

## `mail_tag_deny`

The plus-tags the account has blocked on a name. `name+anything@` works without setup; once a tag is on this list, mail to `name+tag@` is refused, which is how an address that was given to one sender is shut off.

Role: `net-admin` or `mail-manager` for `add` and `remove`; any for `list`. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `sub_action` | Yes | `add`, `remove` or `list` |
| `tag` | For `add` and `remove` | The text after the `+`: 1 to 64 characters, letters, digits and `. _ - + =`. A leading `+` is ignored, upper case is lowered |
| `alias_id` | No | One of the account's names. Default: the dxmail name |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_tag_deny=1&token=$TOKEN&sub_action=add&tag=shop" | jq .
```

### Response

All three sub-actions answer with the list as it is now.

```json
{
  "denied_tags": [
    "shop"
  ],
  "local": "yourname",
  "max": 200,
  "status": "success"
}
```

Adding a tag that is on the list, or removing one that is not, succeeds and changes nothing.

### Side Effects

The mail servers pick the change up within a few seconds.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_sub_action` | `sub_action must be add, remove or list` | Missing or other value |
| 400 | `invalid_tag` | `A tag is the text after the + in the address: 1 to 64 letters, digits and . _ - + =.` | Empty, too long, or other characters |
| 409 | `tag_limit` | `The list holds 200 tags. Remove one first.` | The list is full |
| 404 | `no_alias` | `This account has no name yet.` | No `alias_id` given and no dxmail name |
| 404 | `not_found` | `That name is not on this account.` | `alias_id` is not one of the account's names |

---

## `mail_alias_subject_tags`

Turns subject tags on or off for one of the account's names. When on, mail to the name that was judged unwanted gets a tag at the start of its subject: the kind (`spam`, `phishing`, `scam`, `malware`, `suspicious`) and the two-letter country of the network that delivered it, like `[spam:cn]`, or `[spam]` when the country is not known. Mail that is wanted, and bulk mail, is never changed. Until the account chooses, a name on a domain with relay delivery is on and every other name is off (`subject_tags_default`).

Role: `mail-manager`. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `on` | Yes | `1` on, `0` off, or `default`: back to the default (off for a forward name, on for a name on a relay domain) |
| `alias_id` | No | One of the account's names. Default: the dxmail name |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_alias_subject_tags=1&token=$TOKEN&on=1" | jq .
```

### Response

The name as `mail_alias_list` shows it, and a note.

```json
{
  "alias": {
    "id": 42,
    "local": "yourname",
    "kind": "service",
    "addresses": [
      "yourname@dxmail.ai",
      "yourname@dxmail.si",
      "yourname@dx.email"
    ],
    "paused": false,
    "subject_tags": true,
    "subject_tags_default": false,
    "created_at": "2026-12-04T17:12:12Z"
  },
  "note": "Unwanted mail to this name gets a tag at the start of its subject, like [spam:cn]. Other mail is not changed.",
  "status": "success"
}
```

When the result is off the note reads `Subjects are left as they were sent.`

### Side Effects

The mail servers pick the change up within a few seconds.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_on` | `on must be 0, 1 or default` | Missing or other value |
| 404 | `no_alias` | `This account has no name yet.` | No `alias_id` given and no dxmail name |
| 404 | `not_found` | `That name is not on this account.` | `alias_id` is not one of the account's names |

---

## `mail_destination_add`

Adds a real inbox to forward to and sends it a 6-digit code (good for 15 minutes, 3 tries). Calling it again with the same address sends a new code. Limits: one code a minute and 5 a day per account, 3 a day per inbox, 10 unverified inboxes per 30 days, 2 verified inboxes per account.

Role: `mail-manager`. Plan: required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `address` | Yes | The inbox, like `you@gmail.com`. ASCII, 254 characters at most. Not an address at `dxmail.ai`, `dxmail.si`, `dx.email` or a domain dxmail receives mail for |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_destination_add=1&token=$TOKEN" \
  --data-urlencode "address=you@gmail.com" | jq .
```

### Response

```json
{
  "code_attempts": 3,
  "code_life_minutes": 15,
  "destination": {
    "address": "you@gmail.com",
    "code_expires_at": "2026-12-08T14:35:00Z",
    "id": 7,
    "provider": "gmail",
    "verified": false
  },
  "message": "A 6-digit code is on its way to that inbox. It is good for 15 minutes.",
  "status": "success"
}
```

### Side Effects

Queues the verification mail for the mail servers to send. The mail is text only: the code, and a "Not me" link for a person who did not ask for it (see [`mail_destination_not_me`](#mail_destination_not_me)).

### Errors

The send limits answer HTTP 429 with `retry_after` (seconds) in the body and the same number in a `Retry-After` header.

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_address` | `That does not look like an email address.` | Not a plain ASCII `local@domain` address |
| 400 | `own_domain` | `A dxmail address cannot be a destination. Use the inbox you read your mail in.` | The address is at a domain dxmail receives mail for |
| 403 | `destination_adds_locked` | `Adding inboxes is locked on this account. Write to support@doxx.net.` | Two "Not me" reports against the account |
| 403 | `address_suppressed` | `That inbox cannot be used as a destination.` | The owner of the address asked never to be mailed |
| 409 | `already_verified` | `That inbox is already verified on this account.` | `details.dest_id` carries its id |
| 409 | `destination_limit` | `An account has at most 2 inboxes. Remove one first.` | Two verified inboxes already |
| 409 | `already_added` | `That inbox was just added. Check it for the code.` | Two requests for the same address at the same moment |
| 429 | `rate_minute` | `A code was just sent. Wait a minute before asking for another.` | One code a minute per account |
| 429 | `rate_day` | `You have asked for 5 codes today. Try again tomorrow.` | 5 codes per 24 hours per account |
| 429 | `rate_address` | `That inbox has been sent 3 codes today. Try again tomorrow.` | 3 codes per 24 hours per inbox, across all accounts |
| 429 | `rate_unverified` | `Too many inboxes were added without being verified. Verify one, or try again later.` | 10 unverified inboxes in 30 days |

---

## `mail_destination_verify`

Verifies an inbox with the code that was mailed to it. The first verified inbox starts receiving the account's mail at once (`live: true`). Once mail is being forwarded somewhere, a further inbox is verified here and then put in use with `mail_destination_change` (`next` says so).

Role: `mail-manager`. Plan: required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `dest_id` | Yes | The destination's `id` from `mail_destination_add` or `mail_status` |
| `code` | Yes | The 6 digits from the mail |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_destination_verify=1&token=$TOKEN&dest_id=7&code=123456" | jq .
```

### Response

```json
{
  "destination": {
    "address": "you@gmail.com",
    "id": 7,
    "live": true,
    "provider": "gmail",
    "verified": true
  },
  "live": true,
  "next": "",
  "recipe": {
    "provider": "gmail",
    "title": "Gmail",
    "filter": "deliveredto:you+dxspam@gmail.com OR list:unwanted.dxmail.ai",
    "steps": [
      "Open Gmail in a browser, select the gear, then See all settings.",
      "Open Filters and Blocked Addresses and choose Create a new filter.",
      "Paste the filter text into Has the words, then choose Create filter.",
      "Tick Skip the Inbox (Archive it) and Apply the label, pick a label or folder such as dxmail unwanted, then choose Create filter."
    ],
    "note": "Unwanted mail then goes to that label instead of your inbox. Nothing is deleted.",
    "spam_address": "you+dxspam@gmail.com",
    "list_id": "unwanted.dxmail.ai"
  },
  "status": "success"
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `destination` | object | `id`, `address`, `provider`, `verified`, `live` |
| `live` | bool | Mail is forwarded to this inbox now. `false` for an inbox verified while the account already forwards somewhere |
| `next` | string | `mail_destination_change` when the inbox is verified but not in use, otherwise empty |
| `recipe` | object | The recipe object for this inbox |

Calling it again for an inbox that is already verified answers the same way.

### Side Effects

Queues a confirmation mail to the inbox, carrying the account's addresses and the filter text.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_code` | `Enter the 6-digit code from the mail.` | `dest_id` missing, or `code` is not 6 digits |
| 404 | `not_found` | `That inbox is not on this account.` | `dest_id` is not one of the account's destinations |
| 400 | `no_code` | `There is no code waiting for that inbox. Ask for a new one.` | No code is waiting for the inbox |
| 400 | `code_expired` | `That code has expired. Ask for a new one.` | Older than 15 minutes |
| 400 | `code_wrong` | `That code is not right.` | `details.attempts_left` says how many tries remain |
| 400 | `code_spent` | `That code is used up. Ask for a new one.` | The third wrong guess, and every guess after it. `details.attempts_left` is 0 |
| 409 | `destination_limit` | `An account has at most 2 inboxes. Remove one first.` | Two verified inboxes already |

For `no_code`, `code_expired` and `code_spent`, `mail_destination_add` with the same address sends a new code.

---

## `mail_destination_delete`

Removes an inbox from the account. Refused for the only inbox the mail is forwarded to: change it to another inbox instead. A pending change that involves the inbox is cancelled.

Role: `mail-manager`. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `dest_id` | Yes | The destination to remove |
| `confirm` | Yes | The address of that inbox again, as `mail_status` shows it. The safeguard against removing the wrong one |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_destination_delete=1&token=$TOKEN&dest_id=8" \
  --data-urlencode "confirm=you@icloud.com" | jq .
```

### Response

```json
{
  "deleted": true,
  "dest_id": 8,
  "status": "success"
}
```

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 404 | `not_found` | `That inbox is not on this account.` | `dest_id` is not one of the account's destinations |
| 400 | `confirm_mismatch` | `Type the inbox address to remove it.` | `confirm` is not the destination's address |
| 409 | `only_destination` | `This is the only inbox your mail is forwarded to. Change it to another inbox instead of removing it.` | Use `mail_destination_change` |

---

## `mail_destination_change`

Points the account's mail at a different verified inbox (`mode=replace`, the default) or adds a second one beside the first (`mode=add`). The change takes effect after 72 hours. Every inbox that receives the mail today is told at once, with a link that cancels the change and a link that approves it right away. A change whose notice could not be delivered is dropped, unless the old inbox no longer exists. One change at a time. The change applies to every name of the account.

Role: `mail-manager`. Plan: required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `new_dest_id` | Yes | A verified destination |
| `confirm` | Yes | The address of the new inbox again, as `mail_status` shows it |
| `mode` | No | `replace` (default) or `add` |
| `old_dest_id` | No | The inbox being replaced. Required for `replace` when the mail goes to two inboxes |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_destination_change=1&token=$TOKEN&new_dest_id=8" \
  --data-urlencode "confirm=you@icloud.com" | jq .
```

### Response

```json
{
  "change": {
    "id": 3,
    "mode": "replace",
    "old_dest_id": 7,
    "new_dest_id": 8,
    "requested_at": "2026-12-08T14:20:00Z",
    "effective_at": "2026-12-11T14:20:00Z"
  },
  "live": false,
  "message": "The change takes effect in 72 hours. The inbox your mail goes to now is being told, and can approve it sooner or cancel it.",
  "status": "success"
}
```

When the account's mail is not forwarded anywhere yet there is no inbox to protect and no wait:

```json
{
  "live": true,
  "message": "Your mail is now forwarded to that inbox.",
  "status": "success"
}
```

### Side Effects

Queues the notice mails for the mail servers to send. The notice does not name the new inbox. When the change takes effect, the inboxes that had the mail before are told once more.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 404 | `no_alias` | `This account has no name yet.` | `mail_setup` first |
| 404 | `not_found` | `That inbox is not on this account.` | `new_dest_id` is not one of the account's destinations |
| 409 | `not_verified` | `Verify that inbox with its code first.` | `mail_destination_verify` first |
| 400 | `confirm_mismatch` | `Type the new inbox address to confirm the change.` | `confirm` is not the new destination's address |
| 409 | `already_live` | `Your mail is already forwarded to that inbox.` | Nothing to change |
| 409 | `change_pending` | `A change is already waiting. Cancel it first, or let it finish.` | One change at a time |
| 409 | `destination_limit` | `Your mail already goes to 2 inboxes. Replace one of them instead.` | `mode=add` with two live inboxes |
| 400 | `old_dest_required` | `Say which inbox the new one replaces.` | `mode=replace` with two live inboxes and no `old_dest_id` |
| 400 | `old_dest_not_live` | `Your mail is not forwarded to that inbox.` | `old_dest_id` is not a destination with `live: true` |
| 400 | `invalid_mode` | `mode must be replace or add` | Other value |
| 409 | `notice_not_queued` | `The notice to your current inbox could not be queued. Try again.` | Nobody could be told, so the change was not kept |

---

## `mail_destination_change_cancel`

Cancels a destination change that has not taken effect. From the account: `change_id` with a `mail-manager` or `admin` token. From the notice in the old inbox: the cancel token, by POST, with no account token.

Role: `mail-manager` with `change_id`; none with a link token. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | With `change_id`: the auth token. Without: the cancel link token from the notice mail |
| `change_id` | No | The pending change's `id` from `mail_status` |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_destination_change_cancel=1&token=$TOKEN&change_id=3" | jq .
```

### Response

From the account:

```json
{
  "cancelled": true,
  "change_id": 3,
  "status": "success"
}
```

From the link in the notice:

```json
{
  "cancelled": true,
  "message": "The change is cancelled. Your mail goes where it did before.",
  "status": "success"
}
```

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 404 | `not_found` | `There is no pending change with that id.` | With `change_id`: not the account's, already applied or already cancelled |
| 405 | `post_required` | `Open the link from the mail and confirm on the page.` | Link token sent by GET. A mail scanner following the link must not be able to act |
| 400 | `invalid_link` | `This link is not valid.` | Link token missing or malformed |
| 404 | `invalid_link` | `This link is not valid.` | Link token unknown |
| 409 | `already_applied` | `This change has already taken effect. Write to support@doxx.net.` | Too late to cancel |

A link used a second time after a successful cancel answers success again.

---

## `mail_destination_change_approve`

Approves a destination change from the notice in the old inbox, so it takes effect now instead of after 72 hours.

Role: none (link token from the mail, POST only). Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | The approve link token from the notice mail |

### Example

The link in the notice opens a page that sends this request; it is not called with an account token.

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_destination_change_approve=1&token=APPROVE_LINK_TOKEN" | jq .
```

### Response

```json
{
  "approved": true,
  "message": "Approved. Your mail goes to the new inbox from now on.",
  "status": "success"
}
```

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 405 | `post_required` | `Open the link from the mail and confirm on the page.` | Sent by GET |
| 400 | `invalid_link` | `This link is not valid.` | Token missing or malformed |
| 404 | `invalid_link` | `This link is not valid.` | Token unknown |
| 409 | `already_cancelled` | `This change was cancelled.` | Nothing to approve |
| 409 | `not_applied` | `The change could not be applied. Open your account to see where your mail goes.` | For example, the new inbox was removed meanwhile |

---

## `mail_destination_not_me`

The link in a verification mail for someone who did not ask for it. The address is never mailed again by dxmail, on any account. Two such reports against one account lock its `mail_destination_add`.

Role: none (link token from the mail, POST only). Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | The link token from the verification mail |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_destination_not_me=1&token=NOT_ME_LINK_TOKEN" | jq .
```

### Response

```json
{
  "message": "Done. This address will not be mailed again.",
  "status": "success",
  "suppressed": true
}
```

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 405 | `post_required` | `Open the link from the mail and confirm on the page.` | Sent by GET |
| 400 | `invalid_link` | `This link is not valid.` | Token missing or malformed |
| 404 | `invalid_link` | `This link is not valid.` | Token not recognised |

---

## `mail_filter_recipe`

The one filter to make in the destination mailbox so unwanted mail is sorted there: the text to paste and the steps, for the inbox's provider (Gmail, iCloud Mail and Apple Mail, Fastmail, Outlook, Yahoo Mail, or a general recipe). The steps are done by the person in their own mailbox settings: nothing in this API changes the mailbox.

Role: any. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `dest_id` | One of the two | One of the account's destinations: the recipe with that inbox's own address |
| `provider` | One of the two | `gmail`, `icloud`, `outlook`, `yahoo`, `fastmail` or `other`, for a sample against a placeholder inbox |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_filter_recipe=1&token=$TOKEN&dest_id=7" | jq .
```

### Response

```json
{
  "dest_id": 7,
  "recipe": {
    "provider": "gmail",
    "title": "Gmail",
    "filter": "deliveredto:you+dxspam@gmail.com OR list:unwanted.dxmail.ai",
    "steps": [
      "Open Gmail in a browser, select the gear, then See all settings.",
      "Open Filters and Blocked Addresses and choose Create a new filter.",
      "Paste the filter text into Has the words, then choose Create filter.",
      "Tick Skip the Inbox (Archive it) and Apply the label, pick a label or folder such as dxmail unwanted, then choose Create filter."
    ],
    "note": "Unwanted mail then goes to that label instead of your inbox. Nothing is deleted.",
    "spam_address": "you+dxspam@gmail.com",
    "list_id": "unwanted.dxmail.ai"
  },
  "status": "success"
}
```

With `provider=` there is no `dest_id` in the reply. The samples for the other providers:

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_filter_recipe=1&token=$TOKEN&provider=icloud" | jq .recipe
```

```json
{
  "provider": "icloud",
  "title": "iCloud Mail and Apple Mail",
  "filter": "you+dxspam@icloud.com",
  "steps": [
    "Open Mail on icloud.com in a browser, open Settings, then Rules, and choose Add Rule.",
    "Set the condition to is addressed to and paste the filter text.",
    "Set the action to Move to Folder, pick a label or folder such as dxmail unwanted, then save."
  ],
  "note": "A rule made on icloud.com runs for every device. In Mail on a Mac the same rule is Mail, Settings, Rules, Add Rule: if any recipient contains the filter text, move the message to the mailbox you choose.",
  "spam_address": "you+dxspam@icloud.com",
  "list_id": "unwanted.dxmail.ai"
}
```

```json
{
  "provider": "outlook",
  "title": "Outlook",
  "filter": "unwanted.dxmail.ai",
  "steps": [
    "Open Outlook in a browser, select the gear, then Mail, then Rules, and choose Add new rule.",
    "Add the condition Message header includes and paste the filter text.",
    "Add the action Move to, pick a label or folder such as dxmail unwanted, then save."
  ],
  "note": "You can use the condition To with you+dxspam@outlook.com instead.",
  "spam_address": "you+dxspam@outlook.com",
  "list_id": "unwanted.dxmail.ai"
}
```

```json
{
  "provider": "fastmail",
  "title": "Fastmail",
  "filter": "to:you+dxspam@fastmail.com OR header:\"List-Id:unwanted.dxmail.ai\"",
  "steps": [
    "Open Settings, then Mail rules, and choose to create a rule.",
    "Use the filter text as the rule's search condition.",
    "Choose Move to, pick a label or folder such as dxmail unwanted, then save."
  ],
  "note": "Fastmail can also file this mail on its own: a folder named dxspam receives everything sent to you+dxspam@fastmail.com.",
  "spam_address": "you+dxspam@fastmail.com",
  "list_id": "unwanted.dxmail.ai"
}
```

```json
{
  "provider": "yahoo",
  "title": "Yahoo Mail",
  "filter": "List-Id contains unwanted.dxmail.ai",
  "steps": [
    "In your mail program or your provider's settings, create a rule or filter.",
    "Set the condition: the List-Id header contains unwanted.dxmail.ai.",
    "Set the action: move the message to a label or folder such as dxmail unwanted."
  ],
  "note": "Yahoo Mail's own filters match the sender, recipient, subject and body only, so make this rule in a mail program connected to the mailbox, such as Apple Mail, Outlook or Thunderbird.",
  "list_id": "unwanted.dxmail.ai"
}
```

```json
{
  "provider": "other",
  "title": "Other mail",
  "filter": "List-Id contains unwanted.dxmail.ai",
  "steps": [
    "In your mail program or your provider's settings, create a rule or filter.",
    "Set the condition: the List-Id header contains unwanted.dxmail.ai.",
    "Set the action: move the message to a label or folder such as dxmail unwanted."
  ],
  "list_id": "unwanted.dxmail.ai"
}
```

An inbox that does not take plus addresses gets a recipe on the `List-Id` alone, with no `spam_address`.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_provider` | `dest_id or provider is required` | Neither given |
| 400 | `invalid_provider` | `That provider is not one dxmail has a recipe for.` | `provider` is not one of the six |
| 404 | `not_found` | `That inbox is not on this account.` | `dest_id` is not one of the account's destinations |

---

## `mail_stats`

Daily counts for the account's mail: forwarded, forwarded with the unwanted tag, not forwarded, queued for a later try, and, for mail sent from the dxmail address, sent (`egress`) and refused (`egress_refused`). Counts only; nothing about senders or content is kept.

Role: any. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `days` | No | `7` or `30` (default `30`): how many days of `days` to return |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_stats=1&token=$TOKEN&days=7" | jq .
```

### Response

```json
{
  "days": [
    {
      "day": "2026-12-08",
      "forwarded": 22,
      "tagged": 26,
      "dropped": 0,
      "queued": 0,
      "egress": 0,
      "egress_refused": 0
    },
    {
      "day": "2026-12-07",
      "forwarded": 61,
      "tagged": 48,
      "dropped": 1,
      "queued": 0,
      "egress": 2,
      "egress_refused": 0
    }
  ],
  "status": "success",
  "totals": {
    "30d": {
      "dropped": 1,
      "egress": 2,
      "egress_refused": 0,
      "forwarded": 83,
      "queued": 0,
      "tagged": 74
    },
    "7d": {
      "dropped": 1,
      "egress": 2,
      "egress_refused": 0,
      "forwarded": 83,
      "queued": 0,
      "tagged": 74
    }
  },
  "window": 7
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `days` | array | One entry per UTC day, newest first. A day with no mail has no entry |
| `day` | string | `YYYY-MM-DD` (UTC) |
| `forwarded` | int | Messages forwarded as wanted |
| `tagged` | int | Messages forwarded with the unwanted marking |
| `dropped` | int | Messages not forwarded |
| `queued` | int | Messages queued for a later try because the inbox could not take them |
| `egress` | int | Messages sent from your address |
| `egress_refused` | int | Outbound messages refused |
| `window` | int | The `days` asked for |
| `totals` | object | Sums over the last 7 and 30 days (`7d`, `30d`), whatever `days` was |

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_days` | `days must be 7 or 30` | Other value |

---

## `mail_trace`

Looks up what happened to one message by its trace ID. Not available yet: every valid call answers HTTP 409 with `error_code` `not_implemented`.

Role: any. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `trace_id` | Yes | `dx-` followed by 16 characters, from the `X-Dxmail-Trace` header of the message |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_trace=1&token=$TOKEN&trace_id=dx-abcdefgh234567ab" | jq .
```

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_trace_id` | `A trace ID looks like dx- followed by 16 letters and digits.` | Not the form of a trace ID |
| 409 | `not_implemented` | `Message tracing is not available yet.` | Every valid call, for now. `details.trace_id` repeats the ID |

---

## `mail_domain_add`

Adds a domain the account owns, so chosen names on it can receive mail (`name@yourdomain`, and `name+anything@yourdomain`). Only the names you add receive mail; every other address on the domain is refused. If the domain is already a DNS zone on the same account it is verified at once. Otherwise the reply carries the TXT record to publish; calling again returns the same record. Up to 5 domains per account.

Role: `mail-manager`. Plan: required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `domain` | Yes | An apex you own, like `example.com`. Not a doxx.net TLD (`.doxx`, `.crypto`, ...): those carry no mail from outside |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_domain_add=1&token=$TOKEN&domain=example.com" | jq .
```

### Response

See [Bring Your Own Domain, step 1](#step-1-add-the-domain-mail_domain_add) for the full reply. Its top-level fields:

| Field | Type | Description |
|-------|------|-------------|
| `domain` | object | The domain object |
| `verified` | bool | Ownership is proven |
| `verified_by` | string | `dns_zone` when the domain is a DNS zone on the account. Absent while unverified |
| `verify_record` | object | While unverified: the TXT record to publish, `{name, type, value}` |
| `message` | string | What to do next |

For a domain that is a DNS zone on the account the message reads `Verified: this domain is already a DNS zone on your account. Add the names that should receive mail.`

### Side Effects

Looks up the domain's MX records and keeps the hosts (`prior_mx`), so the domain's own mail host can be offered for relay delivery later.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_domain` | `Enter a domain you own, like example.com.` | Not a domain name |
| 400 | `invalid_domain` | `A .doxx name is inside doxx.net and cannot receive mail from outside. Use a domain like example.com.` | A doxx.net TLD |
| 400 | `invalid_domain` | `That domain belongs to doxx.net.` | `dxmail.ai`, `dx.email`, `doxx.net` and the like |
| 409 | `domain_taken` | `That domain is already set up on another account.` | Verified elsewhere. An unverified claim by someone else does not block you |
| 409 | `domain_limit` | `An account has at most 5 domains. Remove one first.` | Five domains already |
| 409 | `destination_on_domain` | `One of your inboxes is at that domain. Mail for a domain cannot be forwarded to an inbox on the same domain.` | Forward to an inbox at another domain first |

---

## `mail_domain_verify`

Checks that the TXT record for a domain is published and marks the domain verified. Until then the domain forwards nothing and names cannot be added to it. A claim that is not verified within 7 days is dropped.

Role: `mail-manager`. Plan: required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `domain_id` | Yes | The domain's `id` |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_domain_verify=1&token=$TOKEN&domain_id=11" | jq '{verified, verified_by, message}'
```

### Response

The same shape as `mail_domain_add`: `domain` (the domain object), `verified`, `verified_by` (`txt` or `dns_zone`) and `message`.

```json
{
  "verified": true,
  "verified_by": "txt",
  "message": "Verified. Add the names that should receive mail."
}
```

### Side Effects

The mail servers start accepting the domain within a few seconds.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 404 | `not_found` | `That domain is not on this account.` | `domain_id` is not one of the account's domains |
| 409 | `txt_not_found` | `The TXT record is not there yet. DNS changes can take a while to show.` | `details.verify_record` repeats the record, `details.found` is how many TXT values were seen at that name |

---

## `mail_domain_list`

The account's own mail domains: whether each is verified, the TXT record to publish while it is not, how its mail is delivered (forward to the account's inboxes, or relay to the domain's own mail host), what to set up for that (`setup`), and the names on it with their addresses.

Role: any. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_domain_list=1&token=$TOKEN" | jq .
```

### Response

```json
{
  "aliases_per_domain": 50,
  "customer_domains": [
    {
      "id": 11,
      "domain": "example.com",
      "verified": true,
      "verified_at": "2026-12-04T21:40:24Z",
      "mode": "explicit",
      "effective_mode": "explicit",
      "delivery": "forward",
      "relay_mx": "aspmx.l.google.com",
      "relay_plus_address": true,
      "prior_mx": [],
      "setup": {
        "mx": "5 tensor1.dx.email"
      },
      "aliases": [
        {
          "id": 43,
          "local": "hello",
          "kind": "customer",
          "domain_id": 11,
          "domain": "example.com",
          "addresses": [
            "hello@example.com"
          ],
          "paused": false,
          "subject_tags": true,
          "subject_tags_default": false,
          "created_at": "2026-12-04T21:40:33Z"
        }
      ],
      "aliases_max": 50,
      "created_at": "2026-12-04T21:40:24Z"
    }
  ],
  "max": 5,
  "status": "success",
  "verify_record": "_dxmail-verify"
}
```

`customer_domains` holds domain objects. `max`, `aliases_per_domain` and `verify_record` are the limits and the TXT label, as in `mail_catalog`.

---

## `mail_domain_mode`

Sets how a domain decides which addresses receive mail.

- `explicit` (the default): only the names you added with `mail_alias_add`.
- `any`: a catch-all, for a domain in **relay** delivery. Every address is accepted and the domain's own mail host is asked, at RCPT time, whether it exists; its answer is the sender's. An address the host does not know is refused to the sender at once (nothing is scanned, nothing is bounced by dxmail), an address it knows is scanned and relayed as usual. No names need adding: this is how a whole Google Workspace or Microsoft 365 domain goes behind dxmail. On a domain that forwards, `any` is saved but not in effect (HTTP 409 `not_available`, `details.reason` `forward_delivery`): a catch-all is never forwarded into inboxes. It takes effect the moment the domain is switched to relay (`mail_domain_delivery`), and stops if it is switched back.
- `pattern`: saved but not available yet (HTTP 409 `not_available`).

`effective_mode` in every domain object (`mail_domain_list`, `mail_status`) says what is in effect now. Names you did add on a catch-all domain keep their own settings (subject tags, pause, blocked plus-tags); every other address follows the domain.

Role: `mail-manager`. Plan: required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `domain_id` | Yes | The domain's `id` |
| `mode` | Yes | `explicit`, `pattern` or `any` |
| `pattern` | With `mode=pattern` | 1 to 64 characters: letters, digits, `. _ -` and `*` for any run of characters |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_domain_mode=1&token=$TOKEN&domain_id=11&mode=any" | jq .
```

### Response

```json
{
  "domain_id": 11,
  "effective_mode": "any",
  "mode": "any",
  "note": "Every address the domain's mail host accepts receives mail; no names need adding. An address the host does not know is refused to the sender at once, and never forwarded.",
  "status": "success"
}
```

With `mode=explicit` the reply is the same shape with `"effective_mode": "explicit"` and the note `Only the names you add receive mail.`

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_mode` | `mode must be explicit, pattern or any` | Other value |
| 400 | `invalid_pattern` | `A pattern goes with mode=pattern only.` | `pattern` given with `explicit` or `any` |
| 400 | `invalid_pattern` | `A pattern is 1 to 64 characters: letters, digits, . _ - and * for any run of characters.` | `mode=pattern` with a missing or malformed pattern |
| 404 | `not_found` | `That domain is not on this account.` | `domain_id` is not one of the account's domains |
| 409 | `not_available` | `mode any is in effect for relay delivery only: the domain's own mail host says which addresses exist. This domain forwards, so only the names you add receive mail. Your choice is saved and takes effect when the domain is switched to relay.` | `mode=any` on a domain in forward delivery. `details` carries `domain_id`, `mode`, `effective_mode` (`explicit`), `stored` (`true`) and `reason` (`forward_delivery`); `fix` names the `mail_domain_delivery` call |
| 409 | `not_available` | `That mode is not available yet. Your choice is saved; until it is available, only the names you add receive mail.` | `pattern`. `details` carries `domain_id`, `mode`, `effective_mode` (`explicit`) and `stored` (`true`) |

---

## `mail_domain_delivery`

Chooses how the mail of one of the account's verified domains is delivered. `forward` (the default): to the account's inboxes. `relay`: the domain stays at its own mail host (Google Workspace, Microsoft 365, Fastmail, your own server), its MX points at `tensor1.dx.email`, and dxmail delivers each scanned message to that host for the same address. `relay` needs `relay_mx`, the public name of that host; when it is left out, the host the domain already has is used, or else the domain's first MX host from when it was added (`relay_mx_suggested` is then `true`). The host must resolve, must not be dxmail, and must not be the domain itself. Going back to `forward` keeps `relay_mx` for a later switch. A `name@dxmail.ai` address is always forward.

Role: `mail-manager`. Plan: required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `domain_id` | Yes | The domain's `id` |
| `delivery` | Yes | `forward` or `relay` |
| `relay_mx` | With `relay`, see above | A host name like `aspmx.l.google.com` |
| `plus_address` | No | With `relay`: `1` when the host accepts `name+tag@` addresses (the default), `0` when it does not. Answers show it as `relay_plus_address`. Not the `plus_address` of a destination |
| `suspicious` | No | How a verdict the two judges disagreed on is delivered on a relay domain. `junk` (the default): as its class, like every unwanted verdict. `warn`: to the plain address over the clean pool, with `X-Dxmail-Verdict: suspicious` and the `[suspicious:cc]` subject tag as the only warning, so a host that files by the header (Gmail with the inbound-gateway regexp) leaves it in the inbox. Kept when left out; shown as `suspicious` on the domain object |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_domain_delivery=1&token=$TOKEN&domain_id=11&delivery=relay&relay_mx=aspmx.l.google.com" | jq .
```

### Response

See [Bring Your Own Domain, step 5](#step-5-optional-relay-to-the-domains-own-mail-host-mail_domain_delivery) for the full reply and the setup at the mail host. Its top-level fields:

| Field | Type | Description |
|-------|------|-------------|
| `domain` | object | The domain object, with `setup` for the delivery chosen |
| `verified` | bool | Always `true` here |
| `delivery` | string | `forward` or `relay` |
| `relay_mx` | string | The relay host stored |
| `relay_plus_address` | bool | The host accepts plus addresses |
| `relay_mx_suggested` | bool | The host was taken from `prior_mx` because none was given |
| `message` | string | What happens to the domain's mail now |

With `delivery=forward` the message reads `Mail for this domain is forwarded to your inboxes.`

### Side Effects

The mail servers pick the change up within a few seconds. With `relay_mx`, looks the host up in DNS.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_delivery` | `delivery must be forward or relay` | Other value |
| 400 | `invalid_plus_address` | `plus_address must be 0 or 1` | Other value |
| 404 | `not_found` | `That domain is not on this account.` | `domain_id` is not one of the account's domains |
| 409 | `not_verified` | `Verify the domain first.` | `mail_domain_verify` first |
| 400 | `relay_mx_required` | `Enter the host that holds this domain's mailboxes, like aspmx.l.google.com.` | No `relay_mx`, none stored, and no usable host in `prior_mx` (`details.prior_mx`) |
| 400 or 409 | `invalid_relay_mx` | (by reason, below) | The host cannot be the relay host. `details.relay_mx` repeats it, `details.reason` says why |

`details.reason` of `invalid_relay_mx`:

| HTTP | `reason` | Message |
|------|----------|---------|
| 400 | `syntax` | `Enter the name of the mail host, like aspmx.l.google.com.` |
| 400 | `ours` | `That host is dxmail itself. Enter the host that holds this domain's mailboxes, like aspmx.l.google.com.` |
| 400 | `self` | `Enter the host that holds this domain's mailboxes, not the domain itself.` |
| 409 | `loop` | `Mail for that host comes to dxmail, so relaying to it would send the mail in a circle. Enter the host that holds this domain's mailboxes.` |
| 409 | `unresolvable` | `That host does not resolve. Check the name, or enter the host your mail provider gives for the domain.` |
| 409 | `not_public` | `That host does not have a public address, so dxmail cannot deliver to it.` |
| 409 | `lookup_failed` | `That host could not be looked up just now. Try again in a minute.` |

---

## `mail_domain_delete`

Removes a domain from the account. Refused while the domain still has names: remove them first.

Role: `mail-manager`. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `domain_id` | Yes | The domain's `id` |
| `confirm` | Yes | The domain name again, like `example.com`. The safeguard against removing the wrong one |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_domain_delete=1&token=$TOKEN&domain_id=11&confirm=example.com" | jq .
```

### Response

```json
{
  "deleted": true,
  "domain": "example.com",
  "domain_id": 11,
  "status": "success"
}
```

### Side Effects

The mail servers stop accepting the domain within a few seconds. Point the domain's MX somewhere else first, or its mail is refused.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 404 | `not_found` | `That domain is not on this account.` | `domain_id` is not one of the account's domains |
| 400 | `confirm_mismatch` | `Type the domain to remove it.` | `confirm` is not the domain |
| 409 | `aliases_exist` | `This domain still has names. Remove them first.` | `details.aliases` is how many |

---

## `mail_alias_add`

Adds a name on one of the account's verified domains: `name@yourdomain` and `name+anything@yourdomain` then receive mail, forwarded to the account's inboxes, or on a domain with relay delivery passed to the domain's mail host for the same address. Any name that fits the naming rule may be used on your own domain, reserved words included. A name that reads the same as one already on the domain is refused. Up to 50 names per domain.

Role: `mail-manager`. Plan: required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `domain_id` | Yes | A verified domain of the account |
| `local` | Yes | The name, the part before the `@`: 3 to 40 characters `a-z 0-9 . _ -`, starting and ending with a letter or digit, no two separators in a row |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_alias_add=1&token=$TOKEN&domain_id=11&local=hello" | jq .
```

### Response

```json
{
  "address": "hello@example.com",
  "alias": {
    "id": 43,
    "local": "hello",
    "kind": "customer",
    "domain_id": 11,
    "domain": "example.com",
    "addresses": [
      "hello@example.com"
    ],
    "paused": false,
    "subject_tags": false,
    "subject_tags_default": false,
    "created_at": "2026-12-08T14:25:00Z"
  },
  "live_destinations": 1,
  "plus_hint": "Add +anything after the name for a disposable address.",
  "status": "success"
}
```

A name that was removed can be added again on the same domain.

### Side Effects

The mail servers pick the name up within a few seconds.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 400 | `invalid_name` | `Names are 3 to 40 characters: letters and digits, with . _ or - between them.` | The name does not fit the naming rule |
| 400 | `invalid_name` | `Names cannot have two separators in a row.` | `a..b`, `a.-b` |
| 404 | `not_found` | `That domain is not on this account.` | `domain_id` is not one of the account's domains |
| 409 | `domain_not_verified` | `Verify the domain first.` | `mail_domain_verify` first |
| 409 | `name_unavailable` | `That name, or one that reads the same, is already on this domain.` | `j.smith` beside `jsmith` |
| 409 | `alias_limit` | `A domain has at most 50 names. Remove one first.` | Fifty names already |

---

## `mail_alias_delete`

Removes a name from one of the account's own domains. Mail to it is refused from then on. The dxmail name (the one on `dxmail.ai`, `dxmail.si` and `dx.email`) cannot be removed, only paused.

Role: `mail-manager`. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `alias_id` | Yes | The name's `id` |
| `confirm` | Yes | The address again, like `hello@example.com`. The safeguard against removing the wrong one |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_alias_delete=1&token=$TOKEN&alias_id=43" \
  --data-urlencode "confirm=hello@example.com" | jq .
```

### Response

```json
{
  "address": "hello@example.com",
  "alias_id": 43,
  "deleted": true,
  "status": "success"
}
```

### Side Effects

The mail servers stop accepting the name within a few seconds.

### Errors

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 404 | `not_found` | `That name is not on this account.` | `alias_id` is not one of the account's names |
| 409 | `service_alias` | `Your dxmail name cannot be removed. You can pause it.` | A dxmail name is never re-issued, so it is not given up here |
| 400 | `confirm_mismatch` | `Type the address to remove it.` | `confirm` is not the name's address |

---

## `mail_alias_suspicious`

How mail to one name that the two judges **disagreed** on is delivered: the `[suspicious]` band, where most false positives live. `warn`: it reaches the inbox with `X-Dxmail-Verdict: suspicious` and the `[suspicious:cc]` subject tag as the only warning (a host filing by the header, like Gmail with the inbound-gateway regexp, leaves it in the inbox). `junk`: it is treated as its class, like every unwanted verdict. `default`: follow the domain (`mail_domain_delivery` `suspicious=` on a relay domain; `junk` for a forward name). Mail the judges agreed is unwanted is never affected.

Per name. On a catch-all relay domain, add the one address as a name (`mail_alias_add`) to give it a setting of its own; every address you did not add follows the domain.

Role: `mail-manager`. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `on` | Yes | `warn`, `junk` or `default` |
| `alias_id` | No | One of the account's names (`id` in `mail_alias_list`). Default: the dxmail name |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_alias_suspicious=1&token=$TOKEN&alias_id=43&on=warn" | jq .
```

### Response

```json
{
  "alias": {
    "id": 43,
    "local": "support",
    "kind": "customer",
    "domain_id": 11,
    "domain": "example.com",
    "addresses": ["support@example.com"],
    "paused": false,
    "subject_tags": true,
    "subject_tags_default": true,
    "suspicious": "warn",
    "suspicious_default": "junk",
    "created_at": "2026-12-08T14:25:00Z"
  },
  "note": "Mail to this name that the two judges disagreed on reaches the inbox, with X-Dxmail-Verdict: suspicious and a [suspicious] subject tag as the warning. Mail the judges agreed is unwanted is still filed.",
  "status": "success"
}
```

Every alias object (`mail_status`, `mail_alias_list`, `mail_domain_list`, `mail_alias_add`) carries `suspicious` (in effect) and `suspicious_default` (what applies while the name has no choice of its own).

### Errors

| HTTP | `error_code` | Cause |
|------|--------------|-------|
| 400 | `invalid_on` | Not `warn`, `junk` or `default` |
| 404 | `no_alias` | No dxmail name yet and no `alias_id` |
| 404 | `not_found` | `alias_id` is not one of the account's names |

---

## `mail_address_claim`

For a person whose address is on a domain **somebody else** put behind dxmail as a catch-all (relay delivery, mode `any`): holder@example.com on the example.com its owner manages. The owner's token can set things for the whole domain or add names on it; this verb lets the person speak for their one address from their own account, and for nothing else on the domain.

Two calls. With `address` alone, a 6-digit code is mailed to that address (good for 15 minutes, 3 tries). The reply is the same whether or not the address exists. With `address` and `code`, the address becomes a name on that domain owned by the calling account: `alias.id` is what `mail_alias_suspicious`, `mail_alias_subject_tags`, `mail_tag_deny`, `mail_alias_pause` and `mail_alias_delete` act on. Until the person makes a choice the name follows the domain's settings.

What the domain's owner sees: the name in `mail_domain_list` with `claimed: true`, not who claimed it. The owner can remove it (`mail_alias_delete`), and if the owner takes the domain off relay delivery every claim on it ends. A claimed name has no inboxes: it is relayed with the rest of its domain.

Role: `mail-manager`. Plan: not required. Limits: 10 codes a day per account, 3 a day per address, 10 claimed addresses per account.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `address` | Yes | The one address, like `you@example.com`, no plus tag |
| `code` | Second call | The 6 digits from the mail |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_address_claim=1&token=$TOKEN&address=holder@example.com" | jq .
# read the code in that mailbox, then
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_address_claim=1&token=$TOKEN&address=holder@example.com&code=424242" | jq .
```

### Response

First call:

```json
{
  "address": "holder@example.com",
  "code_expires_at": "2026-12-11T13:15:00Z",
  "code_life_minutes": 15,
  "code_attempts": 3,
  "message": "If that address exists, a 6-digit code is on its way to it. It is good for 15 minutes. Call again with the same address and the code.",
  "status": "success"
}
```

Second call:

```json
{
  "alias": {
    "id": 61,
    "local": "holder",
    "kind": "customer",
    "domain_id": 13,
    "domain": "example.com",
    "addresses": ["holder@example.com"],
    "claimed": true,
    "paused": false,
    "subject_tags": true,
    "subject_tags_default": true,
    "suspicious": "junk",
    "suspicious_default": "junk",
    "created_at": "2026-12-11T13:02:11Z"
  },
  "address": "holder@example.com",
  "claimed": true,
  "message": "The address is yours on dxmail. Its settings (mail_alias_suspicious, mail_alias_subject_tags, mail_tag_deny) are yours to change with alias_id 61; the rest of the domain stays with its owner.",
  "status": "success"
}
```

Then, for example, `mail_alias_suspicious=1&alias_id=61&on=warn`.

### Errors

| HTTP | `error_code` | Cause |
|------|--------------|-------|
| 400 | `invalid_address` | Not one address, or it has a plus tag |
| 409 | `not_claimable` | The domain is not behind dxmail as a catch-all relay (the same answer for a domain dxmail does not know) |
| 409 | `own_domain` | The domain is the caller's: `mail_alias_add` instead |
| 409 | `already_claimed` | Already this account's (`details.alias_id`) |
| 409 | `name_unavailable` | Already a name on the domain, the owner's or someone else's |
| 400 | `no_code` | No code pending for that address: ask for one |
| 400 | `invalid_code`, `code_wrong` (`details.attempts_left`), `code_expired`, `code_spent` | The code |
| 409 | `claim_limit` | 10 claimed addresses on the account already |
| 429 | `claim_limit` | Enough codes today (`retry_after`) |

---

## `mail_feedback`

Tell dxmail it was wrong about one message, by the `X-Dxmail-Trace` id on it: `not_spam` when it was wrongly junked or tagged, `is_spam` when it was missed. This is the correction channel for an account or an organisation behind dxmail, and the only one: nothing is forwarded, no mailbox is read, and no address or content reaches doxx.net. The trace id joins to the mail server's own record of the message (hashes, tiers, reasons) for the daily review that tunes the judge for everyone.

**Handing the message over** is a separate, optional choice. By default nothing of the message reaches doxx.net: the trace id alone joins to the mail server's own record. If you want the operators to see exactly what the judge saw, add `message` (the whole source, Show original in Gmail, up to 256 KB), or `headers` (up to 32 KB) and `body` (up to 192 KB). It is stored sealed, read only by the operators to replay it and tune the judge for everyone, and deleted after 30 days. It is never used to remember the sender against your account. For a large message send the token in the `X-Auth` header rather than the form, since an unauthenticated form body is capped at 128 KB.

A correction is **not a list**. It never changes how this account's mail from that sender is judged. To stop a sender for yourself, block it in your mailbox or refuse its plus-tag with `mail_tag_deny`; to keep disagreed verdicts out of Spam, `mail_alias_suspicious` or `mail_domain_delivery` `suspicious=warn`.

One record per message; reporting the same trace again replaces the label. 200 corrections a day per account.

Role: `mail-manager` to report; any token for `sub_action=list`. Plan: not required.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |
| `trace_id` | Yes (to report) | The `X-Dxmail-Trace` header of the message: `dx-` and 16 characters. In Gmail: Show original |
| `label` | Yes (to report) | `not_spam` or `is_spam` |
| `source` | No | `api` (default), `app`, `portal` |
| `message` | No | The whole source of the message, if you choose to hand it over (up to 256 KB). Not together with `headers` or `body` |
| `headers` | No | The message's header block, if you choose to hand it over (up to 32 KB) |
| `body` | No | The message's body, if you choose to hand it over (up to 192 KB) |
| `sub_action` | No | `list`: the account's own corrections of the last 30 days |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_feedback=1&token=$TOKEN&trace_id=dx-bakri2syel3lrkty&label=not_spam" | jq .

# with the message handed over (saved from Show original as message.eml)
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_feedback=1&token=$TOKEN&trace_id=dx-bakri2syel3lrkty&label=not_spam" \
  --data-urlencode "message@message.eml" | jq .
```

### Response

```json
{
  "trace_id": "dx-bakri2syel3lrkty",
  "label": "not_spam",
  "recorded": true,
  "changed": true,
  "note": "Recorded. The message is reviewed by trace id only: nothing of it is read or stored on doxx.net, and nothing about its sender is remembered against your account. Corrections tune the judge for everyone; they are not a list.",
  "status": "success"
}
```

With a message handed over the reply also carries `sample` (`parts`: `message`, `headers`, `body` or `headers+body`; `size`; `kept_days`: 30) and the note says so.

`sub_action=list` returns `feedback` (`trace_id`, `label`, `source`, `created_at`, `updated_at`, `reviewed`), `days` and `per_day`.

### Errors

| HTTP | `error_code` | Cause |
|------|--------------|-------|
| 400 | `invalid_trace_id` | Not `dx-` and 16 characters |
| 400 | `invalid_label` | Not `not_spam` or `is_spam` |
| 400 | `invalid_sample` | `message` together with `headers` or `body` |
| 400 | `sample_too_big` | Over the cap for that field |
| 409 | `mail_unavailable` | The message could not be sealed and was not kept; the correction itself was recorded |
| 429 | `rate_day` | 200 corrections today already (`details.per_day`) |
| 429 | `rate_sample` | 20 handed-over messages today already; the correction still counts without the message |

---

## `mail_egress_status`

Sending as one of the account's addresses. There is nothing to call: the person writes from the inbox their mail is forwarded to (a destination with `live: true`) to `<alias>+<local>=<domain>@<alias-domain>`, where `<alias>` is the account's name and `<local>` and `<domain>` are the two halves of the other person's address; Reply on a forwarded message already goes there. See [Replying and Sending](#replying-and-sending-through-your-address). Tells whether the plan includes it (`enabled`), whether sending is locked and why, the strikes of the last 30 days, the limits, and today's counts. Every outgoing message is scanned; three refused messages in 30 days, or one carrying malware, lock sending until support reviews it. Receiving is never affected. There is nothing to switch on: sending follows the plan.

Role: any. Plan: not required (a lapsed or locked account can still see why).

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `token` | Yes | Auth token |

### Example

```bash
curl -s -X POST https://config.doxx.net/v1/ \
  -d "mail_egress_status=1&token=$TOKEN" | jq .
```

### Response

```json
{
  "status": "success",
  "enabled": true,
  "locked": false,
  "locked_reason": null,
  "locked_at": null,
  "strikes_30d": 0,
  "limits": {
    "first_contact_per_day": 5,
    "first_contact_per_hour": 2,
    "replies_per_day": 100,
    "per_correspondent_per_day": 20
  },
  "today": {
    "egress": 0,
    "egress_refused": 0
  },
  "reply_address_format": "<alias>+<local>=<domain>@<alias-domain>",
  "how_it_works": "Write from an inbox you verified to <alias>+<local>=<domain>@<alias-domain> and the message is sent to <local>@<domain> as <alias>@<alias-domain>: every message is scanned, messages to someone who has never written to you are limited per day, and three refused messages in 30 days (or one carrying malware) lock sending until support reviews it."
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `enabled` | bool | The plan includes sending from your address |
| `locked` | bool | Sending is locked for the account |
| `locked_reason` | string or null | `strikes` (three refused messages in 30 days) or `malware`. `null` when not locked |
| `locked_at` | string or null | RFC 3339. `null` when not locked |
| `strikes_30d` | int | Outbound messages refused in the last 30 days |
| `limits` | object | The limits in effect: `first_contact_per_day`, `first_contact_per_hour`, `replies_per_day`, `per_correspondent_per_day` |
| `today` | object | `egress` (sent) and `egress_refused` (refused), this UTC day |
| `reply_address_format` | string | The form of a reply address |
| `how_it_works` | string | One sentence to show the person |

The same object is `egress` in `mail_status`.

---

## Operator Verbs

These verbs exist in the API and are not for accounts. They are listed so that nobody mistakes them for customer verbs.

### `mail_egress_unlock`

Operator only (infra token in the `X-Auth-Token` header; an account token is refused). Clears the lock on an account's outgoing mail and records when and by whom. The strikes stay: an account unlocked with three of them inside 30 days is locked again by its next refused message.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `user_id` | Yes | The account |
| `by` | No | Who is unlocking, up to 64 characters. Default `infra` |

Returns `unlocked` (`false` when the account was not locked), `account` and `message`. The `account` object: `user_id`, `locked`, `locked_reason`, `locked_at`, `unlocked_at`, `unlocked_by`, `strikes_30d`, `limits` (the four limits in effect) and `overrides` (the same four; `null` = the plan default). The mail servers pick the change up within a few seconds.

### `mail_feedback_review`

Infra token. The corrections accounts reported with `mail_feedback`, across accounts, not yet reviewed, newest first (`days` 1 to 90, default 7; `all=1` includes reviewed ones). Each is a trace id and a label; the review joins the trace id to the mail node's trace record (`/var/spool/dn-mx/trace/`) for the verdict, the tiers and the reasons; the message itself is not on doxx.net. Where the account handed the message over, the entry carries `sample {parts, size}` and `sub_action=sample&id=<feedback id>` returns it (`content {message}` or `content {headers, body}`), sealed at rest and gone after 30 days; replay it with dxscan, fix the judge, keep no copy that outlives the row. `sub_action=reviewed&ids=1,2` marks them looked at. Returns `feedback[]` (`id`, `user_id`, `trace_id`, `label`, `source`, `created_at`, `updated_at`, `reviewed_at`, `sample`), `counts` (`not_spam`, `is_spam`, `with_sample`), `note`.

### `mail_egress_limits`

Operator only (infra token in the `X-Auth-Token` header; an account token is refused). Sets an account's own limits for outgoing mail in place of the plan defaults, or reads them when no limit is given. A limit that is left out is not changed; the word `default` goes back to the plan default; `0` allows none.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `user_id` | Yes | The account |
| `first_contact_per_day`, `first_contact_per_hour`, `replies_per_day`, `per_correspondent_per_day` | No | Each a number from 0 to 100000, or `default` |

Returns `changed`, `account` (as above) and `defaults` (the four plan defaults). The mail servers pick the change up within a few seconds.

Errors of both verbs:

| HTTP | `error_code` | Message | Cause |
|------|--------------|---------|-------|
| 401 | `infra_token_required` | `Unauthorized` | No infra token. An account token does not work here |
| 400 | `invalid_user_id` | `user_id is required` | Missing or not a number |
| 404 | `not_found` | `That account has no dxmail name.` | `details.user_id` repeats it |
| 400 | `invalid_limit` | `<limit> must be a number from 0 to 100000, or the word default` | `mail_egress_limits` only. `details.field` names the limit |

### The mail servers' own channel

The doxx.net mail servers talk to the Config API over a channel of their own: a mail server pulls the directory of names it serves and the mail it has to send, and reports back what it did. That channel is operator only. It is not part of the customer API, it is not in the API manifest, and its contract can change without notice.

---

## Error Codes

Every mail refusal is JSON with `"status": "error"`, a human `message`, an `error_code` to branch on, and usually a `context` string (see [Error Codes](../error-codes.md)). The one exception is a missing or invalid token: HTTP 401 with `message` only.

```json
{
  "context": "mail_filter_recipe: The one filter to make in the destination mailbox so unwanted mail is sorted there: the text to paste and the steps, for the inbox's provider (Gmail, iCloud Mail and Apple Mail, Fastmail, Outlook, Yahoo Mail, or a general recipe). The steps are done by the person in their own mailbox settings: nothing in this API changes the mailbox. | Params: dest_id (one of the account's destinations), or provider (gmail, icloud, outlook, yahoo, fastmail, other) for a sample | Auth: getUserByAuth | Error: That inbox is not on this account. | Fix: mail_status lists the destinations.",
  "error_code": "not_found",
  "message": "That inbox is not on this account.",
  "status": "error"
}
```
HTTP 404

Some refusals carry more under `details`:

```json
{
  "context": "mail_destination_verify: ...",
  "details": {
    "attempts_left": 2
  },
  "error_code": "code_wrong",
  "message": "That code is not right.",
  "status": "error"
}
```
HTTP 400

A mail verb never answers 5xx for something the caller caused or can fix. The only 5xx is `database_error` (HTTP 500), a real server fault: retry, or fail over to a regional endpoint.

### Role (`insufficient_role`)

```json
{
  "context": "mail_setup: ...",
  "error": "insufficient_role",
  "error_code": "insufficient_role",
  "message": "This action requires mail manager privileges. Your token has read-only access.",
  "required_role": "mail-manager",
  "status": "error",
  "your_role": "read-only"
}
```
HTTP 403

`required_role` names the verb's minimum: `mail-manager` for most mail verbs, `net-admin` for `mail_alias_pause` and for `mail_tag_deny` with `add` or `remove` (a `mail-manager` token passes those two as well). An `admin` token passes all of them.

### Plan (`plan_required`)

```json
{
  "context": "mail_setup: ...",
  "error_code": "plan_required",
  "feature": "mail",
  "feature_display": "Email Forwarding",
  "field": "mail_setup",
  "message": "Your doxx.net plan does not support this feature. Please visit https://app.doxx.net/ops/account/subscription to review your plan.",
  "plan": "free",
  "status": "error",
  "upgrade_url": "https://app.doxx.net/ops/account/subscription"
}
```
HTTP 403

### Rate limit (`rate_*`)

The four send limits of `mail_destination_add`. `retry_after` is in seconds, and the same number is in the `Retry-After` header.

```json
{
  "context": "mail_destination_add: ...",
  "error_code": "rate_minute",
  "message": "A code was just sent. Wait a minute before asking for another.",
  "retry_after": 42,
  "status": "error"
}
```
HTTP 429

### All mail error codes

| `error_code` | HTTP | Verbs | Meaning, and what to do next |
|--------------|------|-------|---------|
| `insufficient_role` | 403 | any with a minimum role | The token's role is too low. `required_role` and `your_role` are in the reply: ask the person for a token with the `mail-manager` role, which passes every mail verb (`admin` does too) |
| `plan_required` | 403 | the plan-gated verbs | The plan does not include email forwarding. Stop and tell the person: `upgrade_url` in the reply is where the plan is changed. Retrying does not help |
| `mail_unavailable` | 409 | all but `mail_catalog` | Mail verbs cannot be served by this server right now, or no service domain is live. Try a regional endpoint, or later |
| `database_error` | 500 | all | Server fault. Retry, or use a regional endpoint |
| `invalid_name` | 400 | `mail_setup`, `mail_alias_add` | The name does not fit the naming rule (`naming` in `mail_catalog`). Pick a name that does |
| `name_unavailable` | 409 | `mail_setup`, `mail_alias_add` | Reserved, taken, or reads like a name that is. Pick a different name; the reply never says which name was in the way |
| `already_set_up` | 409 | `mail_setup` | The account has its name already (`details.local`, `details.addresses`). Nothing to do: go on to the inbox |
| `no_alias` | 404 | `mail_alias_pause`, `mail_tag_deny`, `mail_alias_subject_tags`, `mail_destination_change` | The account has no name yet. `mail_setup` first, or pass `alias_id` for a name on your own domain |
| `not_found` | 404 | most | The inbox, name, domain or change is not on this account. Read the ids again from `mail_status`, `mail_alias_list` or `mail_domain_list` |
| `invalid_paused` | 400 | `mail_alias_pause` | `paused` is not 0 or 1 |
| `invalid_sub_action` | 400 | `mail_tag_deny` | `sub_action` is not `add`, `remove` or `list` |
| `invalid_tag` | 400 | `mail_tag_deny` | Not a plus-tag |
| `tag_limit` | 409 | `mail_tag_deny` | 200 blocked tags already |
| `invalid_on` | 400 | `mail_alias_subject_tags` | `on` is not 0, 1 or `default` |
| `invalid_address` | 400 | `mail_destination_add` | Not a plain ASCII `local@domain` address |
| `own_domain` | 400 | `mail_destination_add` | A dxmail address, or one at a domain dxmail receives mail for, cannot be a destination. Use the mailbox the person reads their mail in |
| `destination_adds_locked` | 403 | `mail_destination_add` | Two "Not me" reports against the account. Stop: only support@doxx.net can lift it |
| `address_suppressed` | 403 | `mail_destination_add` | The owner of that address asked never to be mailed. Use another inbox; this cannot be undone from the API |
| `already_verified` | 409 | `mail_destination_add` | The inbox is verified on this account already (`details.dest_id`). Nothing to do; `mail_status` says whether it is `live` |
| `already_added` | 409 | `mail_destination_add` | The inbox was added a moment ago by another request. The code is on its way: go on to `mail_destination_verify` |
| `destination_limit` | 409 | `mail_destination_add`, `mail_destination_verify`, `mail_destination_change` | Two inboxes already. Remove one (`mail_destination_delete`), or with `mail_destination_change` use `mode=replace` and `old_dest_id` |
| `rate_minute`, `rate_day`, `rate_address`, `rate_unverified` | 429 | `mail_destination_add` | A send limit on verification codes. Wait `retry_after` seconds (also the `Retry-After` header) before asking for another code; a code already sent stays good for its 15 minutes |
| `invalid_code` | 400 | `mail_destination_verify` | `dest_id` or `code` missing or malformed. Send `dest_id` and the 6 digits |
| `no_code` | 400 | `mail_destination_verify` | No code is waiting for the inbox. `mail_destination_add` with the same address sends a new one |
| `code_expired` | 400 | `mail_destination_verify` | The code is older than 15 minutes. `mail_destination_add` with the same address sends a new one |
| `code_wrong` | 400 | `mail_destination_verify` | Wrong code, tries left (`details.attempts_left`). Ask the person to read the code again before the tries run out |
| `code_spent` | 400 | `mail_destination_verify` | The tries are used up. `mail_destination_add` with the same address sends a new code |
| `confirm_mismatch` | 400 | `mail_destination_delete`, `mail_destination_change`, `mail_domain_delete`, `mail_alias_delete` | `confirm` does not match. Send the address (or the domain) exactly as the list verbs show it |
| `only_destination` | 409 | `mail_destination_delete` | The only inbox the mail goes to cannot be removed. Move the mail to another verified inbox with `mail_destination_change` first |
| `not_verified` | 409 | `mail_destination_change`, `mail_domain_delivery` | The inbox, or the domain, is not verified yet. `mail_destination_verify` or `mail_domain_verify` first |
| `already_live` | 409 | `mail_destination_change` | The mail already goes to that inbox. Nothing to do |
| `change_pending` | 409 | `mail_destination_change` | A change is waiting already (`pending_changes` in `mail_status`). Let it finish, or cancel it with `mail_destination_change_cancel` |
| `old_dest_required` | 400 | `mail_destination_change` | The mail goes to two inboxes: pass `old_dest_id`, the one being replaced |
| `old_dest_not_live` | 400 | `mail_destination_change` | `old_dest_id` does not receive the mail. Use a destination with `live: true` |
| `invalid_mode` | 400 | `mail_destination_change`, `mail_domain_mode` | Not one of the modes |
| `notice_not_queued` | 409 | `mail_destination_change` | The notice could not be queued; nothing was changed. Call again |
| `post_required` | 405 | the three link-token verbs | A link token must be sent by POST |
| `invalid_link` | 400, 404 | the three link-token verbs | The link token is missing, malformed or unknown |
| `already_applied` | 409 | `mail_destination_change_cancel` | The change has taken effect: too late to cancel. Ask for a change back to the old inbox, or write to support@doxx.net |
| `already_cancelled` | 409 | `mail_destination_change_approve` | The change was cancelled |
| `not_applied` | 409 | `mail_destination_change_approve` | The change could not be applied |
| `invalid_provider` | 400 | `mail_filter_recipe` | Neither `dest_id` nor a known `provider`. Pass `dest_id` for the recipe of a real inbox, or one of the six providers |
| `invalid_days` | 400 | `mail_stats` | `days` is not 7 or 30 |
| `invalid_trace_id` | 400 | `mail_trace` | Not a trace ID |
| `not_implemented` | 409 | `mail_trace` | Tracing is not available yet. Do not retry |
| `invalid_domain` | 400 | `mail_domain_add` | Not a domain that can be added |
| `domain_taken` | 409 | `mail_domain_add` | Verified on another account. It has to be removed there first |
| `domain_limit` | 409 | `mail_domain_add` | Five domains already. `mail_domain_delete` one first |
| `destination_on_domain` | 409 | `mail_domain_add` | One of the account's inboxes is at that domain. Forward to an inbox at another domain first (`mail_destination_change`) |
| `txt_not_found` | 409 | `mail_domain_verify` | The TXT record is not visible yet. Publish `details.verify_record` exactly, wait a few minutes, call `mail_domain_verify` again |
| `invalid_pattern` | 400 | `mail_domain_mode` | A missing, malformed or misplaced pattern |
| `not_available` | 409 | `mail_domain_mode` | `pattern` is saved and not in effect; `any` is saved and not in effect on a forwarding domain (`details.reason` `forward_delivery`): switch the domain to relay or add the names one by one |
| `aliases_exist` | 409 | `mail_domain_delete` | The domain still has names (`details.aliases`). `mail_alias_delete` each, then delete the domain |
| `domain_not_verified` | 409 | `mail_alias_add` | Verify the domain first (`mail_domain_verify`) |
| `alias_limit` | 409 | `mail_alias_add` | Fifty names on the domain already. Remove one first |
| `service_alias` | 409 | `mail_alias_delete` | The dxmail name cannot be removed. Pause it with `mail_alias_pause` |
| `invalid_delivery` | 400 | `mail_domain_delivery` | `delivery` is not `forward` or `relay` |
| `invalid_plus_address` | 400 | `mail_domain_delivery` | `plus_address` is not 0 or 1 |
| `relay_mx_required` | 400 | `mail_domain_delivery` | No relay host given and none to suggest. Pass `relay_mx`, the host that holds the domain's mailboxes |
| `invalid_relay_mx` | 400, 409 | `mail_domain_delivery` | The host cannot be the relay host (`details.reason`). Pass the mail host the provider gives for the domain; for `lookup_failed`, try again in a minute |
| `infra_token_required`, `invalid_user_id`, `invalid_limit` | 401, 400, 400 | the operator verbs | See [Operator Verbs](#operator-verbs) |
