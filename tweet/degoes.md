For decades, the core loop of software engineering was stable: open file, change code, run test, repeat.

The human has been the producer. Every keystroke, every refactor, every debugging session—the programmer's hands on the keyboard and mouse were the rate-limiting step.
The IDE was purpose-built to increase an engineer's productivity.
That was the old flow, prior to the advent of modern AI coding tools like Claude Code.
As best I can determine, in late 2025, many software engineers who were skeptical of AI coding (myself included) took a second look at the technology.
In contrast to the horrors of one-shot vibe coding, agentic coding emerged as a serious tool for the software craftsman, enabling a level of productivity heretofore unimagined.
(I myself managed to write nearly 50,000 lines of quality open-source code in 10 days, which is a matter of public record if you should care to take a look.)
In this new world, humans operate at a higher level of abstraction: they shape specifications, refine constraints, and inspect, correct, and improve the output of coding agents—often using tools that look like they are straight out of the 70’s.

Karpathy has been narrating this shift in public for more than a year. First "vibe coding." Then a "magnitude 9 career earthquake." Then "agentic engineering."
The labels are not the point.
Within months, the primary act of software engineering has begun shifting from the direct production of code to the orchestration of agentic systems that produce code.
For many advanced practitioners, this shift is already complete.
They no longer spend their day editing code. Instead, they specify, delegate, supervise, verify, and recover.
In this new world, I contend that the IDE will not recover.
The Mismatch Is Fatal

Every important design decision in the IDE flows from a single premise: a human edits code.
The premise was so foundational it was invisible—the water the fish didn't notice, the assumption nobody questioned because nobody needed to.
The job change has shattered the premise.

Below, I count seven structural diseases, each named precisely—because naming the disease is the first step toward understanding why the patient cannot be saved.
1. Editor Gravity
The first disease is editor gravity: the IDE's structural inability to organize around anything other than the act of editing code—the very thing that coding agents usurp.
Everything in the environment—every panel, every extension point, every interaction model—orbits the code editor.
That is not a feature of the IDE. That is the IDE.
But agentic work is not editor-first. It is orchestration-first.
JetBrains, a major modern IDE player, recognized this and built Air from scratch around a manager surface for agents.
2. File-First Thinking
The second disease is file-first thinking.
The IDE organizes the world around files and directories. Agentic work organizes the world around specifications, plans, tasks, checkpoints, change-sets, and decisions.
The old question was "What file am I in?"
The new questions are "What is underway? What is stuck? What evidence do I have? Where is my judgment required?"
A tool designed around the former must fail at the latter.
3. Single-Worker Design
The third disease is a single-worker design.
The IDE assumes one workspace, branch, task, and stream of attention.
Effective agentic work demands parallel branches, numerous agents, explicit coordination, and hard isolation boundaries to avoid clobbering.
The IDE has no primitive for any of this, which is why serious practitioners keep rebuilding the missing layer themselves with shell scripts, tmux, worktrees, and custom launchers.
I confess to doing this myself. My own home-grown toolset is called zproj.
Although zproj has the aesthetic qualities of a Soviet parking garage, it works better than anything an IDE has ever offered me for parallel agent orchestration.
4. Supervision Blindness
The fourth disease is supervision blindness.
The IDE assumes the human is the worker, but agentic workflows cast the human as reviewer, escalation point, policy setter, and quality gate.
IDEs do not offer a native agentic workflow. They lack built-in support for reviewing agent work, tracking checkpoints where human approval is required, or coordinating structured handoffs between automated generation and human decision.
This creates a massive gap in effective agent supervision.
Good luck bolting that onto a file tree.
5. Artifact Inversion
The fifth disease is artifact inversion.
The IDE treats source code as the primary artifact and everything else as support material.
But in agentic work, specs, plans, memory files, tasks and instruction files are becoming more central (indeed, whole clones of open source projects have been created simply by feeding agents test suites).
Examples include CLAUDE.md, .cursorrules, AGENTS.md—these are not passive documentation. They are early and primitive forms of executable governance.
Although the agent sees an operating manual, the IDE sees only Markdown—an artifact it cannot support in any meaningful way beyond syntax highlighting.
6. Trust by Default
The sixth disease is trust by default.
The IDE assumes a trusted human operator. Autonomous agents require sandboxing, permissions, rollback, checkpoints, and guard rails.
Once you let a stochastic intern roam your machine with your user privileges, the need for governance becomes very real, very quickly.
Docker, Daytona, E2B, and OpenAI have all built external sandboxing solutions. These exist for one reason: the IDE never provided the primitive.
7. Cloud Intolerance
The seventh disease is cloud-intolerance.
Today, most agentic workflows are local, so it may be surprising to hear me call this a disease.
Yet, I insist on calling this a disease because the necessity of sandboxing and the inevitability of continuous parallelism imply that cloud-first is the future.
The future of agentic workloads is cloud-first, and local second (if at all)—the exact opposite of what virtually every IDE is built for.
Seven structural diseases. Each one is baked into IDEs whose legacy codebases and APIs predate the agentic shift by decades.
The incumbents will try to adapt—you've seen that clearly in VS Code and IntelliJ IDEA.
It will help incrementally, temporarily, and insufficiently.
Yet, the incumbents are not failing because they lack panels and sidebars. They are failing because their architecture presupposes the very thing that is dying.
You cannot bolt a cockpit onto a bicycle and call it an airplane.
Developers Already Left

The strongest evidence for the death of the IDE is not what developers say, but what they do.
And what they are doing—more and more—is leaving the IDE behind as their primary operating environment.
Personally, I stopped opening a tricked-out VS Code, which had long doubled as my IDE. Not on principle, but because I no longer needed it.
I started with one agent running in a VS Code plug-in. I quickly outgrew that and began running multiple instances of VS Code, each with an agent.
Once I became good at wrangling agents, however, I found the editor getting in the way, and I switched to an agent-first workflow.
That pattern is not unique to me.
Steve Sewell—a genuine Cursor power user for over a year, author of the canonical Cursor tips guide—abandoned it for Claude Code after hitting an 18,000-line React component that no IDE-based agent could update cleanly.
Steve's verdict: "There is no going back."
Armin Ronacher—creator of Flask, Jinja, and Click—documented his terminal-first workflow and described the IDE's role as "greatly diminished," using it mostly for final edits.
Flavien Beninca described the move from Cursor to Claude Code not as a tool swap, but as a job change.
That is exactly right.
The Engineer Ascends

Some predicted that coding agents would render engineers obsolete.
Nope. Our primary instrument may be dying, but our job is not dying. It is being elevated.
Code editing is becoming cheap—automatable, delegable, and increasingly commoditized.
What remains scarce is system-level judgment: the ability to design architecture, impose structure and order, to understand and enforce intent, to orchestrate, manage, and govern, and drive inexorable progress toward a desired end state.
In addition to elevation, we must now engineer two systems.
The first is the target system—the product itself. Architecture, reliability, performance, correctness, security. Still our job. Still our responsibility. Still no excuses.
If anything, the bar for product engineering has risen: We are now accountable for code we didn't write, at accelerated volumes that will escape our ability to inspect every line of code for ourselves.
The second system is newer—and much more interesting: we must now engineer the system that produces the product. The Software Development Lifecycle (SDLC) itself is becoming an engineering artifact!
A system you design, build, operate, and refine—just like any other system.
How work is specified. How is it decomposed. How much autonomy the agent gets. What counts as "done" when you didn't write the code yourself. Which judgments can be delegated and which cannot. How to specify and enforce the guard rails that facilitate progress and ultimately determine quality.
These are engineering decisions. Not product or even process decisions masquerading as engineering decisions. Engineering decisions.
This elevation of our job demands new tooling, radically different from an IDE.
The Command Center

A general does not need a rifle. At least, not most days.
Rather, he needs a command center.
The successor to the IDE is not a better editor, another sidebar, or a more delightful chat window. It is a command center for software production.
The emerging terminology for this command center is Agentic Development Environment, and such an environment will be built upon a totally different object model than today’s IDEs.
The IDE's first-class entities are files, tabs, windows, buffers, and terminals.
The command center's first-class entities are domain knowledge, specifications, plans, tasks, agents, sandboxes, checkpoints, and executable policies.
Because of how fast this space is evolving and how close to the frontier it is, how this new command center will look is anyone’s guess.
A few attempts at defining the engineering tool of the future: Antigravity from Google, Air from JetBrains, Warp, Cursor (an IDE trying to pivot to an ADE), and Kiro.
In my opinion, none of these tools is particularly close to cracking the code, even though several have essential elements of an ADE.
A truly game-changing ADE will define a completely new category that cuts across many existing categories, including specification, documentation, governance, testing, linting, and code review.
I believe it must include several core features, which I briefly describe below.
Dashboard
At a glance, humans can see all the work they are responsible for and where it falls in the software development lifecycle. Constant churn, stoppages, and escalating work items will all be especially prominent in the dashboard view, allowing humans to focus their attention where it is most needed.
Decision Inbox
Both the existing team-wide policy and the engineer’s codified preferences mandate that certain classes of decisions be made only with human approval. These decisions will be surfaced in a kind of ‘inbox’ that allows humans to sort through and focus their feedback on the most pressing issues.
Agents
For all the work a human is responsible for, each feature and bug will be led by an agent, which itself uses numerous subagents, each of which is much more transitory and specialized to the task at hand.
In addition to human-initiated agents, governance policies will spawn countless agents—so-called daemon agents—which will do ongoing maintenance to tests, specifications, design documents, and so forth, to manage the different forms of debt continuously introduced by coding agents.
An ADE must expose all these agents for observability, introspection, maintenance, and improvement, and must provide a comprehensive suite of tools to measure, iterate, and improve upon all parts of the agent that are under human control.
Governance
The biggest shift may be executable governance. By governance, I mean the set of policies that define how specifications are developed and refined; how specifications are systematically and reproducibly turned into execution plans; how we know that plans are sufficiently well-developed and fully-specified to proceed to implementation; how we chop up plans into tasks; what types of decisions humans are needed for, versus those which may be made autonomously; what testing and deployment strategies must be followed; how plans are checked and completed tasks tested; and so forth.
At its essence, this is the next generation of the Software Development Lifecycle (SDLC), and crafting, testing, and refining this process is a key responsibility of modern engineers, and therefore, a key feature of agentic development environments.
Knowledge
IDEs are not concerned with knowledge management, but an ADE must be a facilitator of the creation and maintenance of knowledge repositories.
Knowledge exists in many levels: from knowledge of what a system does, which is contained in the code itself, to knowledge of why (frequently stored only in the minds of engineers, second-hand from product owners); the history of decisions that led to the current state; and so forth.
Version control, the code itself, and wikis contain only a tiny fraction of what core engineers store in their brains: an ADE will facilitate the externalization and maintenance of such knowledge, because this knowledge is vital to the repeatable, reliable production of new software.
Self-Evolvable
OpenClaw, Pi, and other wildly successful agentic applications have an ability to modify themselves under user direction. If the purpose of an ADE is to allow humans to not only command an army of agents to produce value, but also to shape the entire software development lifecycle itself, then it must be not just extensible, but aware of its own extension points in the same way that OpenClaw and Pi are.
This is the equivalent of telling your IDE to redefine what testing means (or maybe even add new features to your programming language), and watching the IDE evolve before your eyes, and persist its evolution for your team mates.
This list of core features is by no means complete. I probably missed some core features that some would find obvious.
In addition, I deliberately left out some features, such as session management, which I believe are artifacts of short-term limitations of agentic coding.
In any case, while some specifics may be muddy or contentious, the overall direction seems clear enough: our days of editing text buffers are nearing an end.
In the future, we will operate and engineer the systems that produce software.
Life After the IDE

The future is real, and it's here. But, for now at least, it is also primitive.
Right now, much of what passes for the future is duct tape: shell scripts standing in for orchestration platforms, tmux panes for dashboards, Markdown files for governance, worktree sprawl for parallelism.
Incomplete, fragmented, and yes—occasionally ridiculous.
Good. This is what category emergence looks like. Every major shift starts as improvisation: fragile, obviously unfinished, and obviously necessary.
The ugliness is not evidence against the thesis. It is evident that the center of gravity has already moved, and the finished product has not yet caught up.
The gap between the bricolage and the real thing is where the next billion dollar developer tooling companies will be built.
Personally, I foresee the invention of a full agentic command center, providing a number of core features in a tightly integrated and self-evolvable environment.
Whether this prediction is right or wrong, however, one thing is certain: we are witnessing the final days of the IDE; it is not coming back.
In the future, you will still occasionally edit code. Just as a factory foreman still picks up a wrench from time to time. But you will no longer live in the code editor.
The IDE is dying, and our workbench for the past 50 years will be replaced by tooling that will amplify our leverage to unimaginable levels.
That’s a future I can get behind—how about you?