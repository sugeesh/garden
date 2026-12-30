Date - 03/11/2026

Session Twelve finished the monitoring half of the agent lifecycle, which left deployment as the obvious next stop. We took a detour first. Before deploying an agent, we wanted a better one to deploy, so this session went one layer up the LangChain stack to Deep Agents, following the LangChain Academy course on it.

Deep Agents is described as a harness, a word that gets used loosely. Most of the session was spent finding out what it means, and the answer turned out to be less mysterious than the name.

## What we covered

### Where a plain loop breaks

The loop we built in Session Nine calls a tool, reads the result and decides what to do next. It works well for short tasks. On long ones it fails in three predictable ways:

- **It forgets the plan.** Twenty tool calls in, the original goal is buried far up the message history and the agent drifts.
- **The context floods.** Every search result and page fetch lands in the same window until it is full.
- **One context does everything.** Research, drafting and checking all compete for the same space.

Each has a matching fix: a to-do list, a filesystem and subagents. Those three are most of what Deep Agents provides.

> A better model does not fix this. Better scaffolding around the model does.

### What a harness is

LangChain's open-source stack has three layers. LangGraph is the runtime, handling state, checkpoints and streaming. LangChain is the framework, with `create_agent` and middleware. Deep Agents sits on top as the harness. Each layer trades some control for more things done on our behalf. For anyone coming from Spring, LangGraph is roughly the servlet container, LangChain is Spring MVC, and Deep Agents is a Spring Boot starter: opinionated defaults that can be overridden.

It is tempting to say the harness is the place where the agent runs, but that is only a quarter of it. The documentation groups its work into four: an execution environment, context management, delegation and steering.

> The harness is everything around the model loop: where it acts, how it manages context, how it delegates, and how humans steer it.

### Planning

The `write_todos` tool lets the agent write a task list into its own state and mark each item as pending, in progress or completed. The tool does nothing clever. Its value is that writing the list keeps the goal in front of the model, however long the run gets.

Older tutorials get this wrong now. Since version 0.7, planning is opt-in, so we add `TodoListMiddleware` ourselves.

### A filesystem as memory outside the context

The agent is given file tools: `ls`, `read_file`, `write_file`, `edit_file`, `delete`, `glob` and `grep`. It uses them for notes and drafts it would otherwise have to carry in its messages.

The harness uses the same filesystem behind the scenes. When a tool returns something huge, such as a whole web page, the result is saved to a file and the message history keeps only a short pointer. The agent reads it back a piece at a time when it needs to. The context window is like a CPU's registers, small and expensive, and the filesystem is the heap.

### Subagents

The main agent gets a `task` tool. Calling it starts a subagent with a fresh context, which does the messy work, runs to completion and returns one report. If it made thirty searches along the way, none of them reach the parent.

A subagent is stateless. It gets one message and cannot ask a follow-up question, so the task description has to be complete.

### Skills and memory

Both are just files, and the difference is when they load.

A skill is a folder with a `SKILL.md` file. At the start the agent sees only its name and description, and it opens the full file when a task calls for it. Memory is an `AGENTS.md` file that is loaded into every prompt, so it suits conventions and preferences that always apply.

> Skills are books borrowed from a library. Memory is the sticky note on the monitor.

### Backends: where the files live

The word "virtual" in virtual filesystem matters, because these are not necessarily files on a disk. The agent only writes to paths. A backend decides where the bytes go.

- **StateBackend** is the default. Files live in the state of one thread, and a new thread starts empty.
- **StoreBackend** keeps files in a LangGraph store, so they survive across threads.
- **FilesystemBackend** reads and writes real files. It is for local work, not a web server, where the agent could read secrets such as a `.env` file.
- **Sandboxes** give the agent an isolated machine and a tool for running commands.
- **CompositeBackend** routes different paths to different backends.

It is a repository interface with swappable implementations. The pattern we expect to use most is a composite: scratch by default, with one route for memories that should last.

```python
create_deep_agent(
    backend=CompositeBackend(
        default=StateBackend(),
        routes={
            "/memories/": StoreBackend(
                namespace=lambda rt: ("study-group",),
            ),
        },
    ),
    store=InMemoryStore(),
)
```

Here `/drafts/session-13.md` disappears with the thread, while `/memories/AGENTS.md` is there in every future conversation.

One detail is easy to trip over: the store is passed to the agent, not to the `StoreBackend`. The store is where the data sits, and the backend is only an adapter that turns file operations into store operations. In Spring terms, the store is the `DataSource` bean and the backend is a repository that has it injected.

The namespace matters too. In production it should be set per user, or everyone shares the same memories.

### It is just middleware

This is where the session joined up with Session Nine. Every piece above is a middleware. One adds the file tools, one adds the `task` tool, one summarises long history, and others handle skills, memory, prompt caching and human approval. `create_deep_agent` assembles them in a fixed order, using the same hooks we had already mapped.

> A deep agent is not a new kind of thing. It is our Session Nine loop with the middleware stack already written.

### The harness has a price

Every model call carries the base prompt, the tool descriptions, the skill list and the memory file. Prompt caching softens that, but does not remove it. Simple questions can be over-engineered, with a plan, a file and a subagent for an answer that needed one line. Each subagent is also a complete run with its own tokens.

For a short, single-purpose task, plain `create_agent` is the better choice. Session Twelve's habit applies here as well: compare the cost per trace in LangSmith.

### Four mistakes to make once

- **Memories vanish.** A `StoreBackend` was used, but no store was passed to the agent.
- **Approvals never pause.** `interrupt_on` was set without a checkpointer, which interrupts need in order to resume.
- **Deprecation warnings.** Older code passes the backend as a function. Since version 0.5, pass the instance itself.
- **Skills do not load.** The `SKILL.md` file was never put into the backend before the run.

### Going further with delegation

Planning and delegation are easy to blur. Planning keeps the main agent organised. Delegation keeps its context clean. A long job usually wants both.

The course's example is a music newsletter, where an editor covers four genres. It does not define four subagents. It defines one genre researcher and calls it four times in a single step, so all four run in parallel. This is scatter-gather. A subagent inherits from its parent by default, except for its system prompt, which always has to be written.

Subagents can also run in the background. The question that decides it is whether the main agent needs the result before it can continue. A synchronous subagent is a blocking call, and an asynchronous one is closer to a job queue that hands back an ID.

Four items is a list a model can track. A thousand is not, and a model given that many may stop early and call it finished. Dynamic subagents, still in beta, have the model write a loop and let an interpreter run it.

> The loop is the guarantee, not the model's memory.


## Slides

[[Session 13 — Deep Agents The Harness.pdf]]

