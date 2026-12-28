<img src="assets/mumbai.svg" width="100%" alt="Sudhanshu Singh, Backend Developer in Mumbai. Node.js, TypeScript, Redis, BullMQ, MongoDB and OpenTelemetry." />

<p align="center"><a href="mailto:sudhanshusingh1402@gmail.com"><b>Email Sudhanshu</b></a> &nbsp; / &nbsp; <a href="https://www.linkedin.com/in/sudhanshusingh1402/">LinkedIn</a> &nbsp; / &nbsp; <a href="https://sudhanshu1402.github.io/">Portfolio</a></p>

I build **Node.js and TypeScript services for multi-tenant SaaS**. I started in data analysis. These days, the question I keep coming back to is how much work a single request makes the database do.

On one slow endpoint, MongoDB was sorting entire documents in memory. The indexes were there. The fix was to make the sort carry less data.

## 02 &nbsp; / &nbsp; Pick a project

<a href="https://github.com/sudhanshu1402/keel"><img width="32%" src="assets/keel-pass.svg" alt="@sudhanshu1402/keel • Resume a TypeScript workflow after a crash" /></a> <a href="https://github.com/sudhanshu1402/receipts"><img width="32%" src="assets/receipts-pass.svg" alt="@sudhanshu1402/receipts • Check what an AI agent actually ran" /></a> <a href="https://github.com/sudhanshu1402/nocap"><img width="32%" src="assets/nocap-pass.svg" alt="@sudhanshu1402/nocap • Review commands before they run" /></a>

<p align="center">On npm &nbsp; / &nbsp; <a href="https://www.npmjs.com/package/@sudhanshu1402/keel">@sudhanshu1402/keel</a> · <a href="https://www.npmjs.com/package/@sudhanshu1402/receipts">@sudhanshu1402/receipts</a> · <a href="https://www.npmjs.com/package/@sudhanshu1402/nocap">@sudhanshu1402/nocap</a></p>

## 03 &nbsp; / &nbsp; Follow a request

Four reference projects. Each link drops you into the file where a decision happens.

🟠 **Sign in**　[Which identity provider belongs to this tenant?](https://github.com/sudhanshu1402/enterprise-auth-stack/blob/main/src/secrets.ts)

🟠 **Write**　[Does this record belong in the requested region?](https://github.com/sudhanshu1402/multi-region-mongo-patterns/blob/main/src/residency.ts)

🟢 **Queue**　[Which job should the worker pick up first?](https://github.com/sudhanshu1402/distributed-queue-engine/blob/main/src/queue/producer.ts)

🟡 **Trace**　[Which request produced this log line?](https://github.com/sudhanshu1402/otel-sdk-node/blob/main/src/trace-format.ts)

## 04 &nbsp; / &nbsp; Field notes

I built a Chargebee to HubSpot renewal pipeline with a lock per subscription and idempotent updates. The interesting part is why you need both. A lock stops two workers updating the same subscription at once. A retry can still arrive after the lock is released.

<details>
<summary><a name="the-last-ferry-out-of-mumbai"></a><strong>The last ferry out of Mumbai</strong> · A retry puzzle</summary>

Imagine a ferry booking app. A passenger has one ticket and two debit alerts. The workers never ran at the same time. How did it happen?

<details>
<summary>Read the timeline</summary>

The first worker charged the passenger and crashed before saving the result. The lock expired. The next worker saw an unfinished booking and charged again.

For a payment provider that supports idempotency, reuse the same key for every retry of that payment within the provider’s retention window. [See the replay guarantee in @sudhanshu1402/keel](https://github.com/sudhanshu1402/keel#delivery-guarantee).

</details>
</details>
