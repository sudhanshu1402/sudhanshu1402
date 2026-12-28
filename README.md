<img src="assets/profile-banner.png" width="100%" alt="Mumbai’s Sea Link at night" />

# Sudhanshu Singh · Backend Developer

I build **Node.js and TypeScript** services in Mumbai. My work spans API performance, background jobs and observability for multi-tenant SaaS.

[Email me](mailto:sudhanshusingh1402@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sudhanshusingh1402/) · [Portfolio](https://sudhanshu1402.github.io/)

## Problems I’ve worked on

- **Slow queries.** I traced a slow list endpoint to MongoDB sorting entire documents in memory. Reducing the data being sorted sped up the response.
- **Duplicate renewals.** I built a Chargebee to HubSpot pipeline with idempotent updates and a lock per subscription so concurrent events could be handled safely.
- **Dependency failures.** I built service health checks inside an OpenTelemetry SDK to show which external services were failing.

## Start with a crash

What happens if a worker finishes a step and dies before saving the result? [@sudhanshu1402/keel](https://github.com/sudhanshu1402/keel#delivery-guarantee) shows how TypeScript workflows replay saved steps and where you still need an idempotency key. [Install from npm](https://www.npmjs.com/package/@sudhanshu1402/keel)

I also publish [@sudhanshu1402/receipts](https://github.com/sudhanshu1402/receipts), which checks an agent’s claims against its session transcript, and [@sudhanshu1402/nocap](https://github.com/sudhanshu1402/nocap), a terminal interface for Claude Code.

## Backend reference implementations

| Question | Read the code |
| --- | --- |
| How do you retry a failed job without blocking the API? | [Redis and BullMQ](https://github.com/sudhanshu1402/distributed-queue-engine) |
| What stops a write to the wrong region? | [MongoDB zone sharding](https://github.com/sudhanshu1402/multi-region-mongo-patterns) |
| How does each tenant use its own identity provider? | [SAML and SCIM](https://github.com/sudhanshu1402/enterprise-auth-stack) |
| How do you follow a log line back to a request? | [OpenTelemetry and Pino](https://github.com/sudhanshu1402/otel-sdk-node) |
