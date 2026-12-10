# Agentic Delivery Framework

Autonomous Cortex Agents that carry a Snowflake project through six segments, with a person approving every handoff. This pack is skills only: README and SKILL files. Cortex Code reads them, then generates and runs the SQL and the Streamlit app in the client's account.

## Layout

    agentic-delivery-framework/
    ├── README.md
    ├── 00-platform/                   shared by every segment
    │   ├── orchestration/             roles, control tables, shared tools, orchestrator (DATA_AGENT_RUN, gates, routing)
    │   └── review-app/                Streamlit app: projects, tracker, inbox, approve / modify / reject, exceptions
    ├── 01-discover-and-assess/        Segment 1: Requirements, Discovery, Data Assessment (built)
    ├── 02-architect-and-design/       Segment 2 (next)
    ├── 03-develop-and-integrate/      Segment 3
    ├── 04-test-and-validate/          Segment 4
    ├── 05-deploy-and-release/         Segment 5
    └── 06-operate-and-optimize/       Segment 6


## How Segments Plug In

A segment folder contains:
- `SKILL.md`, with its owner role, agent build order, registry and routing rows, and pilot test;
- one folder per agent: `SKILL.md`, `README.md`, phase references, a data model, an agent specification and a review screen.

The platform never changes when a segment is added. The segment registers rows and supplies review screens.

## Build With Cortex Code

Add the folders as skills, then give Cortex Code this prompt:

    Build the agentic delivery framework in this account using the skills in this pack.
    Use AGENT_DB = <your db>, AGENT_SCHEMA = <your schema>, AGENT_WH = <your warehouse>.
    1. Follow the platform-orchestration skill, Instructions step 1, exactly.
    2. Build Segment 1 with the segment1-discover-and-assess skill, including each agent's SKILL.md,
       data-model and agent-specification references, then register the segment and resume the task.
    3. Build the review app with the platform-review-app skill, including each agent's review-screen reference.
    4. Run the Segment 1 pilot test through the review app and report what each agent produced.
    Keep every object, tool, argument, column and screen key name exactly as specified.
    Run and verify each step before the next.

## Verify During the Pilot

- The `tool_resources` keys for procedure tools, and the thread and message id fields returned by `DATA_AGENT_RUN`.
- That caller's rights for Streamlit in Snowflake are available, so approvals are recorded under the reviewer's own name.
- The `SYSTEM$CLASSIFY` output shape, `SEARCH_PREVIEW`, semantic view privileges, and that `LLM_MODEL` is enabled in the region.
