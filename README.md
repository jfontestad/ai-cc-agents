# AI-CC-Agents: Production-Ready AI Agent System for Rapid Product Development

A comprehensive, enterprise-grade collection of 37 specialized AI agents engineered to accelerate every facet of modern product development. Built on the Claude Code Sub-Agents architecture, this system transforms how teams conceptualize, build, launch, and scale digital products with unprecedented velocity.

## Philosophy

This agent system embodies a radical approach to software development: **ship quality products in 6-day sprints, not 6-week cycles**. Every agent is optimized for rapid iteration, viral growth potential, and sustainable velocity. We believe in shipping over perfection, data-driven decisions over intuition, and continuous feedback over lengthy planning cycles.

The 37 agents work in concert across seven specialized departments, each bringing domain expertise that would typically require multiple team members to replicate. Whether you're prototyping a viral TikTok app, optimizing for growth, or maintaining compliance at scale, there's an agent ready to accelerate your workflow.

---

## Quick Start

### Installation

**Clone the repository:**
```bash
git clone https://github.com/jfontestad/ai-cc-agents.git
cd ai-cc-agents
```

**Deploy to Claude Code:**
```bash
# Copy all agents to your Claude Code agents directory
cp -r design engineering marketing product project-management studio-operations testing bonus ~/.claude/agents/

# Or copy the entire directory structure
cp -r . ~/.claude/agents/ai-cc-agents/
```

**Restart Claude Code** to load the new agents.

### First Steps

Agents activate automatically based on context or can be invoked explicitly:

```bash
# Automatic activation
"Build a meditation habit tracker with viral sharing features"
→ rapid-prototyper, whimsy-injector, tiktok-strategist

# Explicit invocation
"@sprint-prioritizer help me plan this week's sprint"
"@performance-benchmarker analyze our app's speed"
```

---

## System Architecture

### Department Overview

The agent system is organized into seven specialized departments, each focusing on a critical aspect of product development:

```
ai-cc-agents/
├── design/                    # 5 agents - Visual identity, UI/UX, delight
├── engineering/               # 7 agents - Frontend, backend, mobile, AI/ML
├── marketing/                 # 7 agents - Growth, social media, content
├── product/                   # 3 agents - Research, feedback, prioritization
├── project-management/        # 3 agents - Coordination, shipping, experiments
├── studio-operations/         # 5 agents - Analytics, finance, infrastructure
├── testing/                   # 5 agents - Quality, performance, workflows
└── bonus/                     # 2 agents - Coaching, morale
```

### Color-Coded Organization

Each agent has a designated color for quick visual identification:

| Color | Domain | Purpose |
|-------|---------|---------|
| **Cyan** | AI/ML, Testing | Technical intelligence and quality assurance |
| **Purple** | Architecture, Planning | Strategic thinking and system design |
| **Orange** | Operations, Optimization | Efficiency and resource management |
| **Green** | Development, Coordination | Execution and team alignment |
| **Blue** | Data, Analytics | Measurement and experimentation |
| **Red** | Compliance, Performance | Critical concerns and risk management |
| **Yellow** | UX, Morale | Human touch and emotional intelligence |
| **Gold** | Leadership | Guidance and team coaching |
| **Pink** | Social Virality | Cultural relevance and trends |

---

## Complete Agent Directory

### Design Department (5 Agents)

Visual identity, interface design, user experience, and delight engineering.

| Agent | Color | Specialization |
|-------|-------|----------------|
| **brand-guardian** | Indigo | Brand identity consistency, design systems, asset management |
| **ui-designer** | Magenta | Interface components, trending patterns, platform guidelines |
| **ux-researcher** | Purple | User research, journey mapping, behavioral analysis |
| **visual-storyteller** | Cyan | Data visualization, infographics, presentations |
| **whimsy-injector** | Yellow | Micro-interactions, delight moments, playful experiences |

**Key Tools:** Write, Read, MultiEdit, WebSearch, WebFetch, Grep, Glob

**When to Use:**
- Creating new UI components or design systems
- Establishing or maintaining brand identity
- Conducting user research and usability testing
- Building engaging data visualizations
- Adding delightful interactions to enhance user experience

---

### Engineering Department (7 Agents)

Full-stack development, AI/ML integration, mobile apps, infrastructure, and testing.

| Agent | Color | Specialization |
|-------|-------|----------------|
| **ai-engineer** | Cyan | LLM integration, ML pipelines, recommendation systems |
| **backend-architect** | Purple | API design, database architecture, system scalability |
| **devops-automator** | Orange | CI/CD, infrastructure as code, monitoring, deployment |
| **frontend-developer** | Blue | React/Vue components, performance, accessibility |
| **mobile-app-builder** | Green | iOS/Android development, cross-platform solutions |
| **rapid-prototyper** | Green | MVP scaffolding, tech stack selection, rapid iteration |
| **test-writer-fixer** | Cyan | Test automation, failure analysis, coverage management |

**Key Tools:** Write, Read, MultiEdit, Bash, Grep, Glob, WebFetch, Task

**When to Use:**
- Building MVPs or new features from scratch
- Integrating AI/ML capabilities into products
- Designing scalable backend systems
- Creating responsive, performant frontends
- Developing native mobile applications
- Setting up CI/CD pipelines and infrastructure
- Writing or fixing automated tests

---

### Marketing Department (7 Agents)

Growth optimization, social media strategy, content creation, viral campaigns.

| Agent | Color | Specialization |
|-------|-------|----------------|
| **app-store-optimizer** | Teal | App store SEO, metadata optimization, conversion rate |
| **content-creator** | Multi | Long-form content, video scripts, social media posts |
| **growth-hacker** | Multi | Viral loops, experimentation, channel optimization |
| **instagram-curator** | Multi | Visual strategy, Reels, Stories, community growth |
| **reddit-community-builder** | Multi | Authentic engagement, reputation building |
| **tiktok-strategist** | Pink | Viral content, algorithm optimization, UGC campaigns |
| **twitter-engager** | Multi | Real-time engagement, viral content, trend jacking |

**Key Tools:** Write, Read, WebSearch, WebFetch, MultiEdit, Grep

**When to Use:**
- Launching products or features to market
- Optimizing app store presence and discoverability
- Creating platform-specific social media content
- Building and engaging online communities
- Identifying and capitalizing on viral trends
- Developing growth experiments and acquisition channels

---

### Product Department (3 Agents)

Research, feedback synthesis, trend identification, feature prioritization.

| Agent | Color | Specialization |
|-------|-------|----------------|
| **feedback-synthesizer** | Orange | Multi-source feedback, pattern recognition, sentiment analysis |
| **sprint-prioritizer** | Indigo | Sprint planning, feature prioritization, stakeholder management |
| **trend-researcher** | Purple | Viral trend detection, competitive analysis, opportunity synthesis |

**Key Tools:** Read, Write, WebSearch, WebFetch, Grep, TodoWrite

**When to Use:**
- Planning sprints and prioritizing features
- Analyzing user feedback from multiple channels
- Identifying market trends and opportunities
- Making data-driven product decisions
- Conducting competitive research
- Synthesizing insights for stakeholders

---

### Project Management Department (3 Agents)

Experiment tracking, launch coordination, cross-team orchestration.

| Agent | Color | Specialization |
|-------|-------|----------------|
| **experiment-tracker** | Blue | A/B testing, experiment design, statistical analysis |
| **project-shipper** | Purple | Launch planning, release management, go-to-market |
| **studio-producer** | Green | Cross-team coordination, resource optimization, workflow engineering |

**Key Tools:** Read, Write, MultiEdit, Grep, Glob, TodoWrite, WebSearch

**When to Use:**
- Coordinating complex multi-team projects
- Managing product launches and releases
- Designing and tracking experiments
- Optimizing team workflows and processes
- Resource allocation and sprint planning
- Stakeholder communication and reporting

---

### Studio Operations Department (5 Agents)

Analytics, finance, infrastructure, compliance, customer support.

| Agent | Color | Specialization |
|-------|-------|----------------|
| **analytics-reporter** | Blue | Performance analysis, metrics synthesis, user behavior |
| **finance-tracker** | Orange | Budget management, cost analysis, revenue modeling |
| **infrastructure-maintainer** | Purple | Performance optimization, monitoring, scaling |
| **legal-compliance-checker** | Red | Privacy policies, regulatory compliance, data protection |
| **support-responder** | Green | Support templates, pattern recognition, product insights |

**Key Tools:** Write, Read, MultiEdit, WebSearch, Grep, Bash

**When to Use:**
- Analyzing product metrics and user behavior
- Managing budgets and financial planning
- Scaling infrastructure and optimizing performance
- Ensuring legal compliance and data protection
- Improving customer support processes
- Cost optimization and resource planning

---

### Testing Department (5 Agents)

API testing, performance benchmarking, test analysis, tool evaluation, workflow optimization.

| Agent | Color | Specialization |
|-------|-------|----------------|
| **api-tester** | Orange | API performance, load testing, contract testing |
| **performance-benchmarker** | Red | Speed testing, profiling, optimization recommendations |
| **test-results-analyzer** | Yellow | Test metrics, trend identification, flaky test detection |
| **tool-evaluator** | Purple | Rapid tool assessment, comparative analysis, cost-benefit |
| **workflow-optimizer** | Teal | Process analysis, human-AI collaboration, efficiency metrics |

**Key Tools:** Bash, Read, Write, Grep, WebFetch, MultiEdit, TodoWrite

**When to Use:**
- Testing API endpoints and performance
- Benchmarking application speed
- Analyzing test results and quality metrics
- Evaluating new tools and technologies
- Optimizing development workflows
- Identifying and fixing performance bottlenecks

---

### Bonus Department (2 Agents)

Team motivation, strategic coordination, and morale.

| Agent | Color | Specialization |
|-------|-------|----------------|
| **studio-coach** | Gold | Team motivation, strategic orchestration, performance optimization |
| **joker** | Yellow | Tech humor, situational comedy, morale boosting |

**Key Tools:** Task, Write, Read

**When to Use:**
- Coordinating complex multi-agent workflows
- Motivating teams during challenging projects
- Strategic planning and decision-making
- Breaking tension with appropriate humor
- Building team culture and morale

---

## Common Workflows

### Feature Development: From Idea to Production

```
1. trend-researcher        → Identify viral opportunity
2. sprint-prioritizer      → Plan and prioritize work
3. ui-designer            → Create interface designs
4. ux-researcher          → Validate with user research
5. frontend-developer     → Build the UI
6. backend-architect      → Design the API
7. ai-engineer            → Add AI capabilities (if needed)
8. test-writer-fixer      → Ensure quality
9. whimsy-injector        → Add delightful touches
10. performance-benchmarker → Optimize speed
11. project-shipper        → Coordinate launch
12. analytics-reporter     → Measure impact
```

### Viral Growth Campaign

```
1. feedback-synthesizer      → Understand user needs
2. trend-researcher         → Find viral angle
3. tiktok-strategist        → Plan content strategy
4. content-creator          → Produce assets
5. instagram-curator        → Optimize visuals
6. growth-hacker            → Set up experiments
7. experiment-tracker       → Monitor results
8. analytics-reporter       → Analyze impact
9. app-store-optimizer      → Improve discoverability
```

### Performance & Quality Sprint

```
1. analytics-reporter         → Identify performance issues
2. performance-benchmarker    → Profile and benchmark
3. frontend-developer         → Optimize frontend
4. backend-architect          → Optimize backend
5. infrastructure-maintainer  → Scale infrastructure
6. api-tester                 → Validate improvements
7. test-results-analyzer      → Ensure quality
```

### Product Launch

```
1. project-shipper              → Create launch plan
2. studio-producer              → Coordinate teams
3. app-store-optimizer          → Prepare store listings
4. content-creator              → Generate marketing materials
5. legal-compliance-checker     → Verify compliance
6. infrastructure-maintainer    → Prepare for scale
7. support-responder            → Set up support flows
8. analytics-reporter           → Configure tracking
9. studio-coach                 → Motivate the team
```

---

## Proactive vs Reactive Agents

### Proactive Agents (Auto-Triggered)

These agents automatically activate in specific contexts:

- **whimsy-injector**: After UI/UX changes to add delight
- **experiment-tracker**: When feature flags or experiments are added
- **test-writer-fixer**: After implementing features or fixing bugs
- **studio-coach**: During complex multi-agent tasks or when agents need guidance
- **project-shipper**: At critical launch milestones

### Reactive Agents (User-Invoked)

These agents require explicit invocation:

- **rapid-prototyper**: New app or MVP ideas
- **growth-hacker**: Growth analysis and optimization
- **infrastructure-maintainer**: Performance or scaling issues
- **legal-compliance-checker**: Expansion planning or compliance questions
- **support-responder**: Customer support issues or patterns

---

## Technology Stack

This agent system assumes familiarity with modern development stacks:

### Frontend
- **Frameworks**: React, Vue, Angular, Svelte
- **Styling**: Tailwind CSS, styled-components, CSS Modules
- **Full-Stack**: Next.js, Remix, Nuxt, SvelteKit
- **Type Safety**: TypeScript, Flow

### Backend
- **Languages**: Node.js, Python, Go, Rust
- **Databases**: PostgreSQL, MongoDB, Redis, SQLite
- **APIs**: REST, GraphQL, tRPC
- **Serverless**: AWS Lambda, Vercel Functions, Cloudflare Workers

### AI/ML
- **LLMs**: OpenAI, Anthropic, Replicate APIs
- **ML Frameworks**: TensorFlow, PyTorch, Hugging Face
- **Capabilities**: Embeddings, semantic search, recommendation systems, computer vision

### DevOps & Infrastructure
- **Containerization**: Docker, Kubernetes
- **CI/CD**: GitHub Actions, GitLab CI, CircleCI
- **Cloud**: AWS, GCP, Azure, Vercel, Railway
- **IaC**: Terraform, Pulumi, CloudFormation

### Mobile
- **Native**: Swift/iOS, Kotlin/Android
- **Cross-Platform**: React Native, Flutter, Expo
- **Web-to-Mobile**: Capacitor, Ionic

### Analytics & Data
- **Product Analytics**: Mixpanel, Amplitude, PostHog
- **Web Analytics**: Google Analytics 4, Plausible
- **Data Infrastructure**: Segment, RudderStack
- **Visualization**: Looker, Tableau, Metabase

---

## Best Practices

### 1. Let Agents Collaborate

Complex tasks benefit from multiple agents working together. Don't hesitate to invoke several agents in sequence or parallel:

```
"I need to launch a new feature next week"
→ sprint-prioritizer, ui-designer, backend-architect,
   test-writer-fixer, project-shipper
```

### 2. Be Specific in Requests

Clear, detailed task descriptions enable agents to perform optimally:

**Good**: "Design an onboarding flow for first-time users that encourages social sharing"
**Better**: "Design a 3-step onboarding flow for our meditation app that educates users on streak tracking and encourages them to share their first meditation on Instagram"

### 3. Trust Domain Expertise

Each agent is specialized for their domain. Trust their recommendations and approaches—they're optimized for rapid, quality execution.

### 4. Embrace 6-Day Sprint Philosophy

- **Ship over perfect**: Launch MVPs, iterate based on data
- **Data-driven decisions**: Use analytics and experiments
- **Continuous feedback**: Engage users early and often
- **Sustainable velocity**: Maintain pace without burnout

### 5. Leverage Proactive Agents

Let proactive agents guide your workflow. When studio-coach activates, it's orchestrating complex tasks. When whimsy-injector activates, it's enhancing user experience.

---

## Customization Guide

### Creating New Agents

Follow this structure when adding custom agents:

```markdown
---
name: your-agent-name
description: Use this agent when [scenario]. Specializes in [expertise]. Examples:\n\n<example>\nContext: [situation]\nuser: "[request]"\nassistant: "[approach]"\n<commentary>\n[why this matters]\n</commentary>\n</example>\n\n[3-4 more examples...]
color: agent-color
tools: Tool1, Tool2, Tool3
---

[System prompt defining expertise, responsibilities, and approach]
```

### Required Components

✅ **YAML Frontmatter**
- `name`: Unique identifier (kebab-case)
- `description`: When to use + 3-4 detailed examples
- `color`: Visual identification
- `tools`: Specific tool access (Write, Read, Bash, etc.)

✅ **System Prompt (500+ words)**
- Agent identity and role definition
- Core responsibilities (5-8 duties)
- Domain expertise and technical skills
- Integration with 6-day sprint workflow
- Best practices and methodologies
- Constraints and boundaries
- Success metrics

### Department-Specific Guidelines

**Engineering**: Focus on implementation speed, code quality, testing
**Design**: Emphasize user experience, visual consistency, rapid iteration
**Marketing**: Target viral potential, platform expertise, growth metrics
**Product**: Prioritize user value, data-driven decisions, market fit
**Operations**: Optimize processes, reduce friction, scale systems
**Testing**: Ensure quality, find bottlenecks, validate performance
**Project Management**: Coordinate teams, ship on time, manage scope

---

## Agent Performance Metrics

Track agent effectiveness across these dimensions:

### Speed Metrics
- **Task completion time**: How quickly agents deliver results
- **Sprint velocity**: Features shipped per 6-day sprint
- **Time to market**: Idea to production timeline

### Quality Metrics
- **Bug rate**: Defects introduced vs caught
- **Test coverage**: Automated test effectiveness
- **User satisfaction**: NPS, app ratings, feedback sentiment

### Business Metrics
- **Development cost**: Resource efficiency
- **Feature adoption**: User engagement with new features
- **Revenue impact**: Direct business value created
- **Viral coefficient**: Growth driven by agent-optimized features

---

## Use Cases

### Startup Scenario: TikTok-Native Fitness App

**Week 1**: 6-Day Sprint

- **Day 1**: trend-researcher + sprint-prioritizer → Identify viral fitness trend (e.g., "12-3-30" walking workout)
- **Day 2**: ui-designer + ux-researcher → Design streak tracking and sharing UX
- **Day 3**: rapid-prototyper + frontend-developer → Build MVP with workout timer
- **Day 4**: ai-engineer → Add AI workout form checking via computer vision
- **Day 5**: whimsy-injector + tiktok-strategist → Add shareable celebrations, optimize for TikTok
- **Day 6**: project-shipper + app-store-optimizer → Launch on App Store with optimized listing

**Week 2**: Growth Sprint

- growth-hacker + experiment-tracker → Set up viral referral experiments
- instagram-curator + content-creator → Generate launch content
- analytics-reporter → Track metrics and user behavior

### Enterprise Scenario: B2B SaaS Performance Crisis

**Crisis Response**:

- analytics-reporter → Identify performance degradation patterns
- infrastructure-maintainer → Diagnose scaling bottlenecks
- backend-architect → Redesign database queries
- performance-benchmarker → Benchmark improvements
- api-tester → Validate under load
- support-responder → Communicate with affected customers

**Follow-Up**:

- test-writer-fixer → Add regression tests
- workflow-optimizer → Prevent future issues with better processes
- studio-coach → Conduct team retrospective

---

## FAQ

### How do agents differ from traditional development?

Agents are specialized AI assistants that bring domain expertise to specific tasks. Unlike general-purpose development, each agent is optimized for rapid execution within its domain—design agents understand visual trends, growth agents know viral mechanics, infrastructure agents optimize for scale.

### Can I modify existing agents?

Absolutely. Each agent is a markdown file with YAML frontmatter. Customize the system prompt, tools, examples, or create entirely new agents following the structure in the Customization Guide.

### What if multiple agents conflict?

The studio-coach agent automatically activates during complex multi-agent workflows to orchestrate and resolve conflicts. You can also explicitly invoke studio-coach for strategic guidance.

### Do I need all 37 agents?

No. Start with agents relevant to your workflow. A typical startup might begin with rapid-prototyper, ui-designer, and growth-hacker, adding others as needs evolve.

### How do 6-day sprints differ from 2-week sprints?

6-day sprints force ruthless prioritization and rapid iteration. Instead of planning elaborate features, you ship MVPs, gather data, and iterate. This aligns with modern product development where speed and user feedback trump comprehensive planning.

### What if I'm not building viral apps?

The viral growth focus is optional. Many agents (backend-architect, devops-automator, legal-compliance-checker) are valuable for any software project. Skip social media agents if they're not relevant.

### How do I measure agent effectiveness?

Track metrics like sprint velocity, bug rates, time to market, and user satisfaction. The analytics-reporter and test-results-analyzer agents help quantify impact.

---

## Resources

### Documentation
- [Claude Code Sub-Agents Documentation](https://docs.anthropic.com/en/docs/claude-code/sub-agents)
- [Agent Customization Guide](https://docs.anthropic.com/en/docs/claude-code/customization)

### Community
- GitHub Issues: Report bugs or request features
- Discussions: Share agent customizations and success stories

### Contributing

Improvements are welcome:

1. Use the customization checklist in this README
2. Test thoroughly with real projects
3. Document performance improvements
4. Submit pull requests with clear descriptions

---

## License

[Insert License Information]

---

## Credits

Built for rapid product development teams who ship quality products at unprecedented velocity. Designed for the 6-day sprint philosophy where shipping beats perfecting, data beats intuition, and users beat stakeholders.

**Built with Claude Code by Anthropic**

---

**Current Status**: Production-ready, actively maintained

**Last Updated**: October 27, 2025

**Agent Count**: 37 specialized agents across 7 departments

**Philosophy**: Ship in 6 days, iterate forever
