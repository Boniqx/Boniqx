[← Bon Andre Opina](../README.md) &nbsp; · &nbsp; [Relay source](https://github.com/Boniqx/relay)

# Relay

**Field service dispatch** · Python, FastAPI, SQLite, Redis, OpenAI function calling

A technician needs one part to start a job. The agent finds one in stock and recommends dispatch. While the dispatcher reviews the recommendation, someone else takes the part. The original answer was correct when the agent gave it. Acting on it now would send the technician out empty-handed.

### How I handled it

1. The agent reads the job requirements and parts inventory through separate tools. It can recommend dispatch or a hold.
2. A dispatcher reviews the recommendation. The agent has no tool to issue stock or start the visit.
3. On approval, the server checks the job version, requested quantity and current stock again. It records the stock change, job status and audit entry in one transaction.

If a record changed during review, the dispatcher needs a fresh recommendation. Retrying a completed approval cannot issue the same part twice.

This demo uses fictional service records. The optional model integration is limited to selected test cases.
