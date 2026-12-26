# Worked examples: before and after

Three examples: a how-to guide and an explanation (fictional samples), and the opening of
a real README found in the wild. Each shows the draft, the rewrite and what changed.

The first two sample documents are fictional. The numbers and names show the level of
specificity the standards ask for. In a real document, every number, command and name must
come from the code, the config or the user, never from guesswork.

## Example 1: how-to guide

### Before

```markdown
# 🔐 Rotating Your API Keys: A Comprehensive Guide

In today's fast-paced security landscape, rotating API keys is more important than ever.
Whether you're a seasoned developer or just getting started, this guide will walk you
through everything you need to know about key rotation. Let's dive in!

## Why Does Key Rotation Matter?

API keys are the cornerstone of your application's security. They're not just strings of
characters — they're the keys to your kingdom! By rotating keys regularly, you ensure your
systems remain robust, seamless and secure.

## 🚀 Step 1: Create a New API Key

Simply navigate to the dashboard and generate a new API key. It's that easy! Our powerful
platform makes this process seamless.

> 💡 Pro tip: Always keep your new key safe!

## Step 2: Update Your Application

Update the appropriate configuration and you're good to go. Just make sure to use the
right environment variables.

## Conclusion

And there you have it! You've successfully rotated your API key. With these simple steps
in hand, you're now ready to take your security to the next level. I hope this helps!
```

### After

```markdown
# How to rotate an API key

Rotate an API key when a key is exposed, when someone with access leaves the team, or every
90 days. Create the new key first, deploy it, then revoke the old key. Revoking first
breaks requests that still use it.

You need the `admin` role on the workspace and access to the deployment settings of the
service that calls the API.

1. In the dashboard, open **Settings** and select **API keys**.

2. Select **Create key**. Give it a name that identifies the service that uses it, such as
   `payments-sync`, and select **Create**.

3. Copy the key. The dashboard shows it once.

4. Add the key to the service's secret store as `API_KEY`. The command differs by
   deployment:
   - Cloud Run: run `gcloud secrets versions add api-key --data-file=-` and pass the key
     on stdin
   - Kubernetes: set `API_KEY` in the `payments-sync-secrets` secret in the `payments`
     namespace

5. Deploy the service with the new key and send a test request. The response contains
   `"status": "ok"`. If it returns `401`, the service is still using the old key.

6. In the dashboard, find the old key by its prefix and select **Revoke**. Requests with
   the old key now return `401`.

7. Check the API dashboard for 15 minutes. The `unauthorized_requests` chart should stay
   at 0. If it rises, check which service still uses the old key before you continue.

If you do not have access to the secret store, ask the platform team to add the key. Do
not paste keys into chat, issue comments or commit messages.

## Related

Read more about how the API handles keys:

- [API key reference](../reference/api-keys.md) for permissions and limits
- [Two-key rotation](../explanation/key-rotation-overlap.md) for the overlap period
```

### What changed

- **Form.** The draft mixed explanation ("Why does key rotation matter?") into a task
  guide and never gave a workable procedure. The rewrite is a how-to guide: written from
  the reader's task, with a logical sequence, real commands and a check after each risky
  step. Background moved to links.
- **Openers and closers.** Cut the "In today's..." opener, "Let's dive in", "It's that
  easy", "you're good to go", the conclusion and "I hope this helps".
- **Specifics replaced adjectives.** "Update the appropriate configuration" became the
  `API_KEY` value in a named secret, with commands for two deployment targets. "Rotate
  regularly" became "every 90 days" and the events that trigger a rotation.
- **Removed slop.** The emoji headings, "Pro tip" callout, "not just... they're", "robust,
  seamless and secure", "powerful", "simply", "just".
- **Added what a careful operator needs.** When to rotate, what breaks if you revoke first,
  prerequisites, expected output, failure checks and a warning about where never to paste
  keys.

## Example 2: explanation

### Before

```markdown
# 🧠 Why Our Sync Engine Uses a Queue: Unlocking Seamless Data Flow

In the ever-evolving world of data synchronisation, reliability is key. At Acme, we
believe that data should move seamlessly and effortlessly across systems. That's why our
sync engine isn't just using a queue — it's powered by a revolutionary event-driven
architecture that unlocks truly robust performance.

## Why Does This Matter?

A queue is the cornerstone of any modern system. It provides a powerful, flexible and
scalable way to handle data. Without a queue, everything falls apart. It's important to
note that queues decouple producers from consumers, which is great for resilience.

## The Magic Behind the Queue

Under the hood, the sync engine leverages a durable queue to drive data flow. Events are
written to the queue and consumed by workers. This ensures that no data is ever lost. It's
that simple!

## Conclusion

In conclusion, the queue is a game-changer. With this robust foundation in place, you're
all set to take your data synchronisation to the next level!
```

### After

```markdown
# Why the sync engine uses a queue

The sync engine receives changes from customer systems at unpredictable rates. A webhook
can deliver 1,000 events in a minute during a bulk import, or 3 events in an hour.
Downstream services, such as the search index and the billing ledger, cannot absorb the
same spikes. The queue sits between them: it accepts each change when it arrives and lets
workers write it downstream at their own pace.

A queue also lets the engine survive failures without losing data. After a worker writes
an event to the search index, it marks the event as done. If the worker crashes before
that point, the queue delivers the event to another worker. Delivery is at least once, so
downstream writes must be idempotent: a repeated event must leave the same state as the
first.

Before the queue, webhooks called the downstream services directly. One slow billing
response could hold up search indexing for every customer. During a bulk import in March
2024, that coupling turned a 20-minute backlog for one customer into a 6-hour outage for
that customer's tenant. The queue removes the shared dependency: a slow consumer affects
only its own backlog.

We considered a shared database table instead of a queue. A table would have been simpler
to operate, and the database team already had runbooks for it. We chose a queue because
workers need to claim events independently, and the queue's visibility timeout already
provides that claim and retry behaviour. A table would have required us to build and test
that logic ourselves.

The cost is extra operational complexity: one more service to monitor, and a queue lag
alert that needs tuning per environment. We accept that cost for the isolation it gives
each customer. If the engine ever needs to process only one tenant's data at a time, a
per-tenant partition may fit better. At the current scale, it would add cost without a
clear benefit.

## Related

Read more about the sync engine:

- [Retry policy](../reference/retry-policy.md) for backoff intervals and retry limits
- [How to inspect queue lag](../how-to/inspect-queue-lag.md) for the steps in an incident
```

### What changed

- **Form.** The draft has no facts about the system and no "why", only claims. The rewrite
  is explanation: context, reasons, a real trade-off, the alternative that was rejected
  and why, and what the choice costs. No steps or reference tables, only links.
- **Removed slop.** Emoji heading, rhetorical heading "Why does this matter?", "In the
  ever-evolving world", "isn't just using a queue — it's", "unlocks", "robust", "seamless",
  "powerful", "flexible and scalable", "cornerstone", "under the hood", "leverages",
  "drive", "game-changer", "In conclusion", "take it to the next level".
- **Replaced empty claims with mechanisms.** "Ensures that no data is ever lost" became
  how the queue marks events done, redelivers after a crash and why at-least-once delivery
  requires idempotent writes.
- **Gave the trade-off.** The draft claims a queue is simply better. The rewrite explains
  the alternative, why it was rejected and what the queue costs to run.

## Example 3: real README opening (MWA-Electron)

The before text comes from the README of [fitri-hy/MWA-Electron](https://github.com/fitri-hy/MWA-Electron),
an open-source Electron app published under the MIT License (retrieved 27 December 2026).

### Before

```markdown
In today's fast-paced digital environment, managing multiple WhatsApp accounts is often a
necessity, whether you're a 💼 small business owner, 🎧 support agent, or just someone
juggling personal and professional identities.

**MWA-Electron** empowers you to effortlessly run multiple WhatsApp Web accounts within a
single, elegant desktop application. Built on [Electron](https://www.electronjs.org/), it
leverages modern web technologies to deliver a fluid, secure, and lightweight experience.
```

### After

```markdown
# MWA-Electron

MWA-Electron opens several WhatsApp Web accounts in one Electron window. Each account
runs in its own tab with a separate saved *session*. You can stay signed in to a work
number and a personal number at the same time.

The app also includes:

- a lock screen, dark and light themes and auto-replies
- a point of sale for invoices, inventory, reports, customers and vendors
- optional Gemini replies and image generation, using the API key you enter in **Settings**

Sessions are stored on your computer. If you turn on a Gemini feature, the text or image
you send goes to Google's Gemini API.

MWA-Electron is built on [Electron](https://www.electronjs.org/) and released under the
[MIT licence](https://github.com/fitri-hy/MWA-Electron/blob/main/LICENSE).
```

### What changed

- **Replaced an audience list with what the app is.** "Whether you're a small business
  owner, support agent..." told the reader who might care. The rewrite opens with what
  MWA-Electron does: several WhatsApp Web accounts in one Electron window.
- **Facts from the code.** One persistent `<webview>` partition per tab
  (`persist:<tab.id>` in `public/assets/js/electronAPI.js`), tabs saved to `tabs.json`
  (`main.js`), lock screen, dark and light themes, auto-replies and the point-of-sale
  routes for invoices, inventory, reports, customers and vendors (`app.js`).
- **Removed slop.** "In today's fast-paced digital environment", the 💼 and 🎧 emoji,
  "empowers you to effortlessly", "elegant", "leverages modern web technologies" and
  "fluid, secure, and lightweight".
- **Chunked the paragraphs.** The opening is now a 3-sentence paragraph, a lead-in line
  and 3 parallel bullets, then two short paragraphs. Every paragraph carries one idea and
  has similar weight, and sentences stay short and even.
- **Formatted with purpose.** Bold marks the **Settings** control the reader must use.
  Italics mark the defined term *session*. Underlined links point to Electron and the MIT
  licence, with link text that names the destination. Nothing else is decorated.
- **Fixed a privacy claim.** The README also says MWA-Electron "never transmits your chats
  or credentials externally", but the app ships a Gemini integration that sends content to
  Google's API. The rewrite says sessions stay on your computer and names the condition
  under which data leaves it.
