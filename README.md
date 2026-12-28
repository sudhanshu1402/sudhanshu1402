<img src="assets/profile-banner.png" width="100%" alt="The Mumbai skyline and the Sea Link after dark" />

<h1 align="center">Sudhanshu Singh</h1>
<p align="center"><strong>Backend Developer &nbsp; / &nbsp; Mumbai, India</strong><br>
Node.js &nbsp; · &nbsp; TypeScript &nbsp; · &nbsp; MongoDB &nbsp; · &nbsp; Redis &nbsp; · &nbsp; BullMQ</p>
<p align="center"><a href="mailto:sudhanshusingh1402@gmail.com"><strong>Email me</strong></a> &nbsp; / &nbsp; <a href="https://www.linkedin.com/in/sudhanshusingh1402/">LinkedIn</a> &nbsp; / &nbsp; <a href="https://sudhanshu1402.github.io/">Portfolio</a></p>

I build APIs and background jobs for multi-tenant SaaS. My favourite debugging question is **“What happened in the gap between those two logs?”**

At work, I traced a slow API to MongoDB sorting entire documents in memory. I also built a Chargebee to HubSpot renewal pipeline with per-subscription locks and idempotent updates. Here’s a small puzzle about why both matter.

## The last ferry out of Mumbai

Imagine you’re on call for a ferry booking app. A passenger has one ticket, two debit alerts and a perfectly reasonable question.

```diff
  21:04:01   booking F42   seat 7A reserved
+ 21:04:02   payment       charge accepted
- 21:04:03   worker        connection lost
  21:04:08   booking F42   retry started
+ 21:04:09   payment       charge accepted
```

**Which change would you ship?** Pick one to see what happens.

<details>
<summary><strong>A &nbsp; / &nbsp; Lock the booking while the worker runs</strong></summary>

The first worker holds the lock. It dies, the lock expires and the next worker takes over. The two charges happened seconds apart. Neither worker ever had to run at the same time as the other.

A lock helps with **overlap**. We still need to handle **replay**.

</details>

<details>
<summary><strong>B &nbsp; / &nbsp; Save a checkpoint after every successful charge</strong></summary>

Move the crash one line earlier.

```ts
const payment = await charge(booking)
// The worker dies here.
await saveCheckpoint(payment)
```

The provider remembers the charge. Our worker has no record of it. Checkpoints let us skip saved steps, but this step still looks unfinished.

</details>

<details>
<summary><strong>C &nbsp; / &nbsp; Give the same payment attempt the same key on every retry</strong></summary>

**That’s the change I’d ship.** With a provider that supports idempotency, send the same key and parameters on every retry of this payment. Within the provider’s retention window, a retry can return the original result without charging again.

Use a new key for a genuinely new purchase. Keep the lock for concurrent updates and the checkpoint for recovery.

[See how @sudhanshu1402/keel handles replay →](https://github.com/sudhanshu1402/keel#delivery-guarantee)

</details>

## Three tools I publish on npm

| Package | The question behind it |
| :--- | :--- |
| [**@sudhanshu1402/keel**](https://www.npmjs.com/package/@sudhanshu1402/keel) | [Which steps can a TypeScript workflow skip after a restart?](https://github.com/sudhanshu1402/keel) |
| [**@sudhanshu1402/receipts**](https://www.npmjs.com/package/@sudhanshu1402/receipts) | [The agent says the tests passed. What did it actually run?](https://github.com/sudhanshu1402/receipts) |
| [**@sudhanshu1402/nocap**](https://www.npmjs.com/package/@sudhanshu1402/nocap) | [Can I see what Claude Code is about to do in plain English?](https://github.com/sudhanshu1402/nocap) |

## Follow a request through the code

Four independent reference projects. Pick the part of the request you want to inspect.

**01 &nbsp; Sign in** &nbsp; → &nbsp; [Resolve a tenant’s SAML configuration](https://github.com/sudhanshu1402/enterprise-auth-stack/blob/main/src/secrets.ts)<br>
**02 &nbsp; Write** &nbsp; → &nbsp; [Reject a region mismatch before a MongoDB write](https://github.com/sudhanshu1402/multi-region-mongo-patterns/blob/main/src/residency.ts)<br>
**03 &nbsp; Queue** &nbsp; → &nbsp; [Hand a background job to BullMQ](https://github.com/sudhanshu1402/distributed-queue-engine/blob/main/src/queue/producer.ts)<br>
**04 &nbsp; Trace** &nbsp; → &nbsp; [Connect a log entry to an OpenTelemetry span](https://github.com/sudhanshu1402/otel-sdk-node/blob/main/src/trace-format.ts)

---

<p align="center"><strong>What’s the strangest retry bug you’ve seen?</strong><br>
<a href="mailto:sudhanshusingh1402@gmail.com">sudhanshusingh1402@gmail.com</a></p>
