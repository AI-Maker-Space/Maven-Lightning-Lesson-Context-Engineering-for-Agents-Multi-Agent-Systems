<p align = "center" draggable=”false” ><img src="https://github.com/AI-Maker-Space/LLM-Dev-101/assets/37101144/d1343317-fa2f-41e1-8af1-1dbb18399719" 
     width="200px"
     height="auto"/>
</p>

# OpenAI Agents SDK - Calendar Research Assistant with Context Engineering

A practical demonstration of **context engineering** techniques using the OpenAI Agents SDK to build a multi-agent calendar preparation system.

## 🎯 What This Teaches

**Context Engineering** - The practice of structuring inputs and environments to maximize AI performance:
- Structured prompts that define clear roles and behaviors
- Type constraints using Pydantic models
- Reasoning effort controls for analysis depth
- Progressive context enrichment through agent chains
- Parallel context preservation across async operations

> Throughout the notebook, look for **> NOTE: Context Engineering** blocks that highlight these techniques in action.

## 🤖 The System

**Multi-Agent Architecture:**
- **Calendar Agent**: Fetches Google Calendar events
- **Event Analyzer**: Determines research topics (medium reasoning)
- **Research Agent**: Performs web searches
- **Preparation Guide Agent**: Synthesizes comprehensive guides (high reasoning)
- **Orchestrator**: Coordinates agents with context flow and parallel processing

**Output:** Actionable preparation guides with insights, checklists, talking points, and questions.

## 🚀 Quick Start

### Prerequisites
1. **OpenAI API Key** from [platform.openai.com](https://platform.openai.com/)
2. **Google Calendar Token** from [OAuth Playground](https://developers.google.com/oauthplayground/)
   - Use scope: `https://www.googleapis.com/auth/calendar.events`

## 📖 Key Concepts

**Why Context Engineering Matters:**
- Reduces ambiguity in AI responses
- Ensures consistent, predictable outputs
- Enables sophisticated multi-step reasoning
- Maximizes relevance and accuracy

**Best Practices Demonstrated:**
- Agent specialization and separation of concerns
- Progressive context enrichment
- Error resilience and parallel processing
- Structured outputs with type safety

## 🔗 Resources

- [OpenAI Agents SDK](https://platform.openai.com/docs/agents)
- [Model Context Protocol](https://platform.openai.com/docs/guides/tools-connectors-mcp)
- [Context Engineering](https://www.clearpeople.com/blog/context-engineering-ai-differentiator)

---

**Created for**: Maven Lightning Lesson on Context Engineering for Agents & Multi-Agent Systems
