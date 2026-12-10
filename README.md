# AI Dev Atlas

A searchable directory for developers learning to build software with AI. The homepage and this README organize resources into five subject tables. The links prioritize guides, tutorials, courses and articles that explain an idea—not just a tool's homepage or source code.

## AI fundamental

Learn the building blocks behind AI development: models, prompting, context, MCP connections and reusable skills.

| What you want to do | Level | Resource | What it helps you understand |
|---|---|---|---|
| Learn AI fundamentals | Beginner | [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) | Core ML ideas through short explanations, visualizations and exercises. Useful background, but you can skip it if you already know ML basics. |
| Learn AI fundamentals | Beginner → Advanced | [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1) | How language models and the Transformers ecosystem work, with practical chapters using models, datasets and tokenizers. |
| Learn prompt engineering | Beginner → Advanced | [Learn Prompting: Introductory Course](https://learnprompting.org/docs/introduction) | A structured, model-independent course on writing prompts, with examples and more advanced modules to explore as you gain experience. |
| Connect tools with MCP | Beginner → Intermediate | [Model Context Protocol: Introduction](https://modelcontextprotocol.io/introduction) | Understand how an MCP client connects an AI app to servers that expose tools and data, instead of building a separate integration for each app. |
| Connect tools with MCP | Intermediate → Advanced | [Build an MCP Server](https://modelcontextprotocol.io/docs/develop/build-server) | Follow a tutorial to create a server that exposes tools to an MCP client, then connect it to a compatible host. |
| Find or create a skill | Beginner → Intermediate | [Agent Skills Open Format](https://agentskills.io/home) | How a skill folder uses SKILL.md for instructions and can include scripts or references that an agent loads when relevant. |
| Study practical agent skills | Intermediate → Advanced | [Five Agent Skills I Use Every Day](https://www.aihero.dev/5-agent-skills-i-use-every-day) | Walks through examples such as turning an idea into a spec and encoding TDD as repeatable instructions. Learn what makes a skill useful before adapting the pattern to another agent or repo. |
| Understand context engineering | Intermediate → Advanced | [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Explains how prompts, tools, retrieved information and conversation state combine into an agent's context—and how to choose what information it needs at each step. |

## Dev with AI

Use AI tools while developing software: coding assistants, project specs, model APIs and application frameworks.

| What you want to do | Level | Resource | What it helps you understand |
|---|---|---|---|
| Learn AI engineering | All levels | [AI Hero by Matt Pocock](https://www.aihero.dev/) | Matt Pocock's learning platform for engineers building with AI: find courses, tutorials and events on practical AI engineering. |
| Make your first model request | Beginner → Intermediate | [OpenAI Developer Quickstart](https://platform.openai.com/docs/quickstart) | Set up an API key and call a model from code. The same request/response pattern applies across model providers. |
| Use AI in everyday coding | Beginner → Intermediate | [Here's How I Use LLMs to Help Me Write Code](https://simonwillison.net/2025/Mar/11/using-llms-for-code/) | A practitioner's working habits, expectations and examples for using an LLM as a coding assistant without handing over engineering judgment. |
| Give a coding agent project context | Beginner → Intermediate | [A Complete Guide to AGENTS.md](https://www.aihero.dev/a-complete-guide-to-agents-md) | Explains what belongs in repository instructions, why oversized files hurt, and how to organize context so different coding agents can use it. |
| Understand spec-driven development | Beginner → Advanced | [Spec-Driven Development: What Does It Mean?](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) | Explains writing specifications before AI-generated code, distinguishes different depths of SDD and surveys tools while remaining about the development approach. |
| Plan a feature with an agent | Intermediate → Advanced | [Plan Feature skill](skills/plan-feature/SKILL.md) | A project-agnostic skill with seven templates for documentation-first planning, independent steps, difficulty-based subagent assignments, step E2E checks and separate final testing, code/ADR review and manual verification. Includes decision and progress logs; no other skills are required. |

## Create Agent

Understand how agents use tools and decide what to do next, and when a fixed workflow is a better fit.

| What you want to do | Level | Resource | What it helps you understand |
|---|---|---|---|
| Design a production agent | Intermediate → Advanced | [12-Factor Agents: Principles for Reliable AI Software](https://www.humanlayer.dev/blog/12-factor-agents) | Practical principles for building reliable agentic software: keep control flow explicit, compose ordinary software with model calls, and design for real production use. |
| Understand agent design | Intermediate → Advanced | [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) | Learn the difference between fixed workflows and agents that choose their own steps, common design patterns, and when simpler systems are better. |

## AI data

Connect models to your own information with retrieval, search and data-grounded responses.

| What you want to do | Level | Resource | What it helps you understand |
|---|---|---|---|
| Choose patterns for an AI feature | Intermediate → Advanced | [Patterns for Building LLM-Based Systems](https://eugeneyan.com/writing/llm-patterns) | A practitioner overview of RAG, evaluations, caching, guardrails and user feedback. Helps you choose an approach based on the problem, not a particular vendor. |

## Other

Useful AI development resources that do not fit neatly into the four main subjects.

| What you want to do | Level | Resource | What it helps you understand |
|---|---|---|---|
| Learn a specific AI topic | Beginner → Intermediate | [DeepLearning.AI Courses](https://www.deeplearning.ai/courses/) | Browse short courses on topics like AI coding workflows, agents and retrieval; choose one relevant to your work. |
| Build useful LLM evaluations | Intermediate → Advanced | [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) | A practitioner guide to combining simple tests, trace review and human feedback to improve AI features. Apply the evaluation process with whichever tools you use. |
| Build safer AI apps | Intermediate → Advanced | [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | Review common LLM application risks, such as prompt injection and unsafe outputs, and use them as a checklist for design and testing. |


## Maintaining the directory

`index.html` is a dependency-free static page containing the resource tables, styling and filtering behavior. This README is the Markdown version of those tables.

When adding or changing a resource:

1. Prefer a tutorial, article, course or concept guide over a bare project or tool homepage.
2. A tool-specific resource is welcome when it explains a reusable pattern readers can apply elsewhere.
3. Keep the table row in `index.html` and the matching README table in sync.
4. Keep each row's `data-level`, `data-subject` and `data-search` values in step with the available filters.
5. Remove links that no longer teach something useful instead of keeping a long list for its own sake.

The current links were checked on **December 7, 2026**; check the source pages again when updating.
