<picture><source media="(max-width: 480px)" srcset="assets/profile/banner-narrow.svg"><source media="(max-width: 1070px)" srcset="assets/profile/banner-mid.svg"><img width="100%" src="assets/profile/banner.svg" alt="Sudhanshu Singh · Backend developer. I build backends that keep working when everything around them doesn’t. Node.js and TypeScript."></picture>

<p align="center"><a href="mailto:sudhanshusingh1402@gmail.com"><strong>Email</strong></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/sudhanshusingh1402/">LinkedIn</a> &nbsp;·&nbsp; <a href="https://sudhanshu1402.github.io/">Portfolio</a> &nbsp;·&nbsp; <a href="https://sudhanshu1402.github.io/Sudhanshu-Singh.pdf">Résumé</a></p>

I’m **Sudhanshu Singh**, a backend developer in Mumbai. At **Testlify**, I build APIs and background jobs with Node.js, TypeScript, MongoDB, Redis and BullMQ.

**[Crash a worker after a write](https://sudhanshu1402.github.io/failure-lab/)** · [Check an AI agent’s claim](https://sudhanshu1402.github.io/failure-lab/#agents) · [Explore five system designs](https://sudhanshu1402.github.io/system-design-portal/)

A slow list API had the right indexes. I sped it up by giving MongoDB less data to sort in memory. [Compare two sorts on synthetic data](https://sudhanshu1402.github.io/#lab).

**[Run Keel in your browser](https://sudhanshu1402.github.io/studio/#play)** · [See what happened in 1,000 worker crashes](https://sudhanshu1402.github.io/recovery/) · [Watch in 60 seconds](https://sudhanshu1402.github.io/recovery/#film)

[60-second profile](https://sudhanshu1402.github.io/brief/) · [Engineering notes](https://sudhanshu1402.github.io/#writing) · [Projects Playground](https://sudhanshu1402.github.io/playground/) · [Pulse status](https://pulse-status.sudhanshusingh1402.workers.dev/)

## Open source

<p><a href="https://sudhanshu1402.github.io/studio/#play"><picture><source media="(max-width: 480px)" srcset="assets/profile/keel-narrow.svg"><source media="(max-width: 1070px)" srcset="assets/profile/keel-mid.svg"><img width="100%" src="assets/profile/keel.svg" alt="keel · Durable workflows for TypeScript. Resume from a saved step."></picture></a></p>

In [keel’s recovery test](https://github.com/sudhanshu1402/keel/blob/1221c142d94919275a99a623e8c5dcb0840f7895/tests/recovery.test.ts#L43-L81), one process crashes after a mock charge. Another ships the order without charging twice.

**[Choose where keel crashes](https://sudhanshu1402.github.io/#demo/keel)** · [Check a claim with receipts](https://sudhanshu1402.github.io/#demo/receipts) · [Review a command with nocap](https://sudhanshu1402.github.io/#demo/nocap)

<p align="center"><a href="https://github.com/sudhanshu1402/receipts"><picture><source media="(max-width: 480px)" srcset="assets/profile/receipts-narrow.svg"><source media="(max-width: 1070px)" srcset="assets/profile/receipts-mid.svg"><img width="49%" src="assets/profile/receipts.svg" alt="receipts · Match an AI agent’s claims to the commands it ran."></picture></a> <a href="https://github.com/sudhanshu1402/nocap"><picture><source media="(max-width: 480px)" srcset="assets/profile/nocap-narrow.svg"><source media="(max-width: 1070px)" srcset="assets/profile/nocap-mid.svg"><img width="49%" src="assets/profile/nocap.svg" alt="nocap · Review risky actions before Claude Code runs them."></picture></a></p>

<details>
<summary><strong>Source, tests and npm</strong></summary>

**[keel](https://github.com/sudhanshu1402/keel/blob/1221c142d94919275a99a623e8c5dcb0840f7895/src/runtime.ts#L314)** · [Crash recovery](https://github.com/sudhanshu1402/keel/blob/1221c142d94919275a99a623e8c5dcb0840f7895/tests/recovery.test.ts#L43-L81) · [npm](https://www.npmjs.com/package/@sudhanshu1402/keel)

**[receipts](https://github.com/sudhanshu1402/receipts/blob/e0e1291a14e9ac56a7d41062416a0891c0e924d4/src/analyze.js)** · [Claim check](https://github.com/sudhanshu1402/receipts/blob/e0e1291a14e9ac56a7d41062416a0891c0e924d4/tests/analyze.test.js#L12-L18) · [npm](https://www.npmjs.com/package/@sudhanshu1402/receipts)

**[nocap](https://github.com/sudhanshu1402/nocap/blob/915bf482ce6d697a10fa01adaf82a382769bdbab/src/permission/riskClassifier.ts)** · [Risk check](https://github.com/sudhanshu1402/nocap/blob/915bf482ce6d697a10fa01adaf82a382769bdbab/test/riskClassifier.test.ts#L26-L30) · [npm](https://www.npmjs.com/package/@sudhanshu1402/nocap)

</details>

## Reference builds

**[Redis + BullMQ](https://github.com/sudhanshu1402/distributed-queue-engine)** · If shutdown stalls, the worker exits with an error. [Try demo](https://sudhanshu1402.github.io/#demo/distributed-queue-engine)

**[MongoDB](https://github.com/sudhanshu1402/multi-region-mongo-patterns)** · Reject writes outside the tenant’s region. [Try demo](https://sudhanshu1402.github.io/#demo/multi-region-mongo-patterns)

**[SAML + SCIM](https://github.com/sudhanshu1402/enterprise-auth-stack)** · Map sign-in groups to roles and provision users. [Try demo](https://sudhanshu1402.github.io/#demo/enterprise-auth-stack)

**[OpenTelemetry](https://github.com/sudhanshu1402/otel-sdk-node)** · Attach trace and span IDs to Pino logs. [Try demo](https://sudhanshu1402.github.io/#demo/otel-sdk-node)

**[LLM assessment pipeline](https://github.com/sudhanshu1402/llm-assessment-pipeline)** · Check a model’s answer against a schema before storing it. [Try demo](https://sudhanshu1402.github.io/#demo/llm-assessment-pipeline)

<details>
<summary>Code, tests and design notes</summary>

[Worker shutdown](https://github.com/sudhanshu1402/distributed-queue-engine/blob/616013262be0506e7c6be5382a8af083404c2ca8/src/worker/shutdown.ts) · [Test](https://github.com/sudhanshu1402/distributed-queue-engine/blob/616013262be0506e7c6be5382a8af083404c2ca8/src/__tests__/shutdown.test.ts#L23-L31)

[Region checks](https://github.com/sudhanshu1402/multi-region-mongo-patterns/blob/5f7b25b61c659e3c96bd5b5a6d9dc06cc12d6b7f/src/residency.ts) · [Test](https://github.com/sudhanshu1402/multi-region-mongo-patterns/blob/5f7b25b61c659e3c96bd5b5a6d9dc06cc12d6b7f/tests/residency.test.ts#L21-L34)

[Role mapping](https://github.com/sudhanshu1402/enterprise-auth-stack/blob/e90f3a8635cb9064868b719b17a8f3bca02a0b89/src/auth/saml.ts) · [Test](https://github.com/sudhanshu1402/enterprise-auth-stack/blob/e90f3a8635cb9064868b719b17a8f3bca02a0b89/tests/saml.test.ts#L56-L69)

[Trace IDs](https://github.com/sudhanshu1402/otel-sdk-node/blob/759ab5d731f726b814bd91fa31dfdc98f8100723/src/trace-format.ts) · [Test](https://github.com/sudhanshu1402/otel-sdk-node/blob/759ab5d731f726b814bd91fa31dfdc98f8100723/tests/trace-format.test.ts#L32-L45)

[Why 260 jobs produced 264 writes](https://sudhanshu1402.github.io/notes/delivery/) · [When a failed command counts as success](https://sudhanshu1402.github.io/notes/claims/)

</details>

## How I work

**Boring tools first.** Novelty is a cost you pay at 3 a.m.

**Design for retries.** I built a pipeline that syncs renewals from Chargebee to HubSpot. A lock per subscription prevents overlapping updates. Idempotent writes make retries safe.

**Make failures visible.** I built health checks inside an OpenTelemetry SDK to pinpoint failing external services.

[sudhanshusingh1402@gmail.com](mailto:sudhanshusingh1402@gmail.com)
