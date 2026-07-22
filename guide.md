⚡
QUICK FIX

Quick answer: Most skills add tokens. Only five patterns actually cut them: (1) Output compression — terse responses, no filler (65-75% per message). (2) First-pass accuracy — encode your conventions so the agent gets it right once and you skip costly re-prompts (the biggest win). (3) Code scripts over markdown — executable scripts beat natural-language instructions by up to 90%. (4) MCP server pruning — unload unused servers; a single one can cost 18,000 tokens/turn. (5) Context injection — cache/compress repeated project context instead of re-sending it raw. Stack all five and a 150,000-token session drops to 25,000-40,000.
"I'm trying to reduce token usage, but I haven't found any good Skills that help." That Reddit post has 340 upvotes because most skills ADD tokens. Here are the five patterns that actually cut them.

My Claude Code bill last month was $87. Not outrageous. But when I broke down where the tokens went, the math was depressing.

About 40% was filler. "Certainly! I'd be happy to help you refactor that function. Let me walk you through the changes step by step..." That preamble costs money. It adds nothing. Multiply it by 200 interactions and you're paying for a polite assistant who won't stop explaining things you didn't ask to have explained.

Another 30% was re-prompts. The agent built the wrong thing because the instructions were ambiguous. I described the fix. It rebuilt. Two round trips instead of one. Double the tokens for the same output.

The last 30% was actual useful work.

Here's the uncomfortable truth about agent skills and token usage: most skills increase your token consumption. They add context. They add instructions. They add quality checks. All of which cost tokens. The question isn't "which skills reduce tokens?" It's "which skill patterns change the token math in your favor?"

Five patterns. Tested. Measured. Here's what actually works.

Pattern 1: Output compression (the "Caveman" approach)

The most talked-about token optimization right now is a skill that forces the agent to communicate in terse, direct language. The community calls it the "Caveman" skill. It strips every response of filler phrases, polite openers, transitional sentences, and step-by-step explanations you didn't ask for.

Without compression: "I've successfully completed the refactoring of the authentication module. The changes include updating the token validation logic, restructuring the middleware chain, and adding comprehensive error handling. Here's a detailed walkthrough of each change..." That's 45 tokens of pure wrapping around the actual content.

With compression: "Auth module refactored. Token validation updated. Middleware restructured. Error handling added." Same information. 12 tokens.

The numbers: A typical response runs 300-500 tokens without compression. With aggressive compression, the same response runs 80-150 tokens. Over 30 exchanges in a session, that's 9,000 to 12,000 tokens saved. Towards AI benchmarked the pattern at 75% reduction per session. Anthropic's own data shows a task that took 15 back-and-forth messages and 12,000 tokens without a skill took 2 questions and 6,000 tokens with one.

Output compression token savings per response type: code explanations, bug responses, and architecture advice each shrink 65-75% when filler is stripped

The catch: compressed output reads cold. For code generation and technical work, that's fine. For customer-facing content or anything where tone matters, you want the full output. The skill should be toggleable, not permanent.

Pattern 2: First-pass accuracy (get it right the first time)

Here's the pattern that nobody talks about because it doesn't look like a token optimization. But it's the biggest one.

A skill that catches bugs before you commit means fewer "fix the bug I just introduced" conversations. Each bug-fix round trip consumes tokens. A skill that knows your project's testing framework generates tests that pass on the first run instead of requiring "the test fails, fix it" follow-ups. An architecture skill that knows your conventions prevents the agent from generating code in the wrong pattern, which you then have to ask it to redo.

The math: Every re-prompt costs a full round trip. The agent re-reads the context, processes the correction, and generates a new response. One re-prompt on a 30,000-token context costs 30,000+ tokens in re-read plus 500+ in generation. Prevent one re-prompt per session and you save more tokens than any output compression skill.

MindStudio benchmarked five token-cutting skills and found the pattern consistent: fewer misunderstandings lead to fewer re-prompts lead to fewer tokens. Explicit planning leads to less context re-loading. Verification during the session leads to fewer bugs caught afterward and fewer follow-up sessions.

The highest-ROI token reduction isn't making responses shorter. It's making responses correct the first time. One prevented re-prompt saves more tokens than 20 compressed responses.

This is why agent skills that encode your project conventions matter so much. A skill that tells the agent "use functional components, never class components" prevents a wrong-architecture generation that costs 50,000+ tokens to fix.

Pattern 3: Code scripts over markdown instructions

This one's counterintuitive. Most skills are written as markdown: natural language instructions that the agent reads and follows. Makes sense. The agent understands language.

But MindStudio published data showing that executable code scripts reduce tokens by up to 90% compared to markdown instructions for the same task. Why?

Code scripts vs markdown instructions: a verbose markdown tool description versus the equivalent code script that does the same job in a fraction of the tokens, up to 90% reduction

Markdown instructions are verbose by nature. "When the user asks you to process data, first check if the file exists, then read the contents, then validate the format, then..." That's a paragraph of instructions the agent reads and interprets on every invocation.

A code script does the same thing in 10 lines of actual code. The agent doesn't need to interpret instructions. It runs the script. Less reading, less reasoning, less token consumption.

The additional benefit: code scripts are more reliable. Natural language instructions leave room for interpretation. "Validate the format" means different things depending on the model's mood. A script that checks isinstance(data, dict) and 'id' in data does exactly one thing, every time.

For skills that perform a consistent, repeatable action (data processing, file management, API calls, format conversion), write them as code scripts. Save markdown instructions for skills that genuinely need flexible interpretation.

Pattern 4: MCP server pruning (the invisible token drain)

Each MCP server connected to your agent loads its tool definitions into the context window. Every message. Every turn. Whether or not you use those tools in this particular interaction.

MindStudio measured the overhead: a single MCP server can cost up to 18,000 tokens per turn in tool definition overhead. Connect three feature-rich MCP servers and you're burning 50,000+ tokens per conversation on tool schemas the agent never calls.

One analysis found that MCP tool definitions can consume 24% or more of the available context window before a single conversation message is sent. That's not a skill costing tokens. That's infrastructure eating your budget.

The fix is simple but often overlooked: unload MCP servers you're not actively using. If today's task doesn't need the GitHub integration, disconnect it. If you only need Slack for this session, don't also load Jira, HubSpot, and Google Drive. (For more on where MCP fits versus skills, see our guide on agent Skills vs MCP.)

Anthropic addressed this partially in January 2026 with MCP Tool Search, which dynamically loads tool definitions only when they'd consume more than 10% of context. But the underlying tension remains. The fewer MCP connections you load, the more context remains for actual work.

This is one area where managed platforms have a structural advantage. On BetterClaw, smart context management handles skill and integration loading automatically. 200+ verified skills are available but only the ones relevant to the current task consume context tokens. No manual MCP pruning. No 18,000-token tool definitions sitting in every message. Free plan with 1 agent and 500 credits a month. $49/month on Pro. BYOK with zero markup.

Pattern 5: Context injection over context re-sending

The AI Context Stack pattern (popularized by an open-source GitHub repo in 2026) addresses the most wasteful token pattern of all: re-sending the same project context in every conversation.

Project structure: 800 tokens. Dependencies: 600 tokens. Coding standards: 400 tokens. Architecture decisions: 700 tokens. API docs: 500 tokens. Previous decisions: 400 tokens. Total: 3,400 tokens sent at the start of every single conversation.

Ten conversations per day: 34,000 tokens wasted on repeated context. Monthly: over 1,000,000 tokens that represent zero new information.

The solution: store context in a persistent, efficient format and inject it on demand rather than re-sending it raw every time. This is fundamentally what prompt caching does at the provider level (Anthropic's 90% discount on cached tokens). But you can also implement it at the skill level by structuring your context as compressed, pre-processed summaries rather than raw files.

The pattern: instead of loading your entire project README (2,000 tokens), create a condensed context summary (200 tokens) that captures the critical decisions and conventions. The agent gets what it needs to work correctly in 10% of the tokens. If it needs the full document, it can request it.