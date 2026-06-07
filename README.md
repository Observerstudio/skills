# Observer Studio — Agent Skills Library

A curated library of Claude Code skills for the Observer Studio team. Covers design, development, marketing, and AI building workflows.

---

## Quick Install

Install all skills globally in one shot:

```bash
# Design
npx skills add anthropics/skills@frontend-design -g -y
npx skills add vercel-labs/agent-skills@web-design-guidelines -g -y
npx skills add leonxlnx/taste-skill@high-end-visual-design -g -y
npx skills add leonxlnx/taste-skill@design-taste-frontend -g -y
npx skills add sleekdotdesign/agent-skills@sleek-design-mobile-apps -g -y
npx skills add arvindrk/extract-design-system@extract-design-system -g -y
npx skills add heygen-com/hyperframes@css-animations -g -y
npx skills add ibelick/ui-skills@fixing-motion-performance -g -y
npx skills add addyosmani/web-quality-skills@accessibility -g -y
npx skills add addyosmani/web-quality-skills@performance -g -y

# Figma
npx skills add figma/mcp-server-guide@implement-design -g -y
npx skills add figma/mcp-server-guide@figma-generate-library -g -y

# Development
npx skills add vercel-labs/agent-skills@vercel-react-best-practices -g -y
npx skills add wshobson/agents@nextjs-app-router-patterns -g -y
npx skills add wshobson/agents@typescript-advanced-types -g -y
npx skills add anthropics/skills@webapp-testing -g -y
npx skills add wshobson/agents@e2e-testing-patterns -g -y
npx skills add heygen-com/hyperframes@tailwind -g -y
npx skills add wshobson/agents@tailwind-design-system -g -y
npx skills add supabase/agent-skills@supabase -g -y
npx skills add github/awesome-copilot@typescript-mcp-server-generator -g -y

# Marketing
npx skills add coreyhaines31/marketingskills@seo-audit -g -y
npx skills add coreyhaines31/marketingskills@copywriting -g -y
npx skills add coreyhaines31/marketingskills@marketing-psychology -g -y
npx skills add coreyhaines31/marketingskills@content-strategy -g -y
npx skills add coreyhaines31/marketingskills@marketing-ideas -g -y

# AI Building
npx skills add anthropics/skills@mcp-builder -g -y
npx skills add anthropics/skills@claude-api -g -y

# Orchestration
npx skills add wshobson/agents@workflow-orchestration-patterns -g -y
npx skills add qodex-ai/ai-agent-skills@multi-agent-orchestration -g -y

# Spec
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v0.9.5
```

> **Note:** You need Claude Code installed (`npm install -g @anthropic-ai/claude-code`) and `npx skills add` allowed in your global settings. Add this to `~/.claude/settings.json` under `permissions.allow`:
> ```json
> "Bash(npx skills add *)"
> ```

---

## Skill Directory

### Design

| Skill | Source | What it does |
|---|---|---|
| `frontend-design` | anthropics/skills | Core frontend design principles and patterns |
| `web-design-guidelines` | vercel-labs/agent-skills | Web visual quality and layout standards |
| `high-end-visual-design` | leonxlnx/taste-skill | Premium aesthetic judgment for polished UIs |
| `design-taste-frontend` | leonxlnx/taste-skill | Design taste applied to frontend implementation |
| `sleek-design-mobile-apps` | sleekdotdesign/agent-skills | Mobile UI design patterns and best practices |
| `extract-design-system` | arvindrk/extract-design-system | Extract design tokens from any public website |
| `css-animations` | heygen-com/hyperframes | CSS animation patterns and motion design |
| `fixing-motion-performance` | ibelick/ui-skills | Diagnose and fix slow or janky animations |
| `accessibility` | addyosmani/web-quality-skills | WCAG compliance and accessible UI patterns |
| `performance` | addyosmani/web-quality-skills | Web performance auditing and optimization |

### Figma

| Skill | Source | What it does |
|---|---|---|
| `implement-design` | figma/mcp-server-guide | Implement Figma designs as code |
| `figma-generate-library` | figma/mcp-server-guide | Generate design system component libraries in Figma |

> Figma plugin skills (`figma:figma-use`, `figma:figma-generate-design`, etc.) are loaded automatically when the Figma plugin is connected.

### Development

| Skill | Source | What it does |
|---|---|---|
| `vercel-react-best-practices` | vercel-labs/agent-skills | React patterns and best practices from Vercel |
| `nextjs-app-router-patterns` | wshobson/agents | Next.js App Router architecture patterns |
| `typescript-advanced-types` | wshobson/agents | Advanced TypeScript type system patterns |
| `webapp-testing` | anthropics/skills | Web app testing strategies and patterns |
| `e2e-testing-patterns` | wshobson/agents | End-to-end testing with Playwright/Cypress |
| `tailwind` | heygen-com/hyperframes | Tailwind CSS utility patterns |
| `tailwind-design-system` | wshobson/agents | Building design systems with Tailwind |
| `supabase` | supabase/agent-skills | Supabase database, auth, and realtime patterns |
| `typescript-mcp-server-generator` | github/awesome-copilot | Generate MCP servers in TypeScript |

### Marketing

| Skill | Source | What it does |
|---|---|---|
| `seo-audit` | coreyhaines31/marketingskills | SEO audit and optimization recommendations |
| `copywriting` | coreyhaines31/marketingskills | Conversion-focused copywriting frameworks |
| `marketing-psychology` | coreyhaines31/marketingskills | Behavioral psychology principles for marketing |
| `content-strategy` | coreyhaines31/marketingskills | Content planning and distribution strategy |
| `marketing-ideas` | coreyhaines31/marketingskills | Campaign ideation and creative briefs |

### AI Building

| Skill | Source | What it does |
|---|---|---|
| `mcp-builder` | anthropics/skills | Build MCP servers to extend Claude's capabilities |
| `claude-api` | anthropics/skills | Claude API reference — models, pricing, tool use, streaming |

### Orchestration

| Skill | Source | What it does |
|---|---|---|
| `workflow-orchestration-patterns` | wshobson/agents | Patterns for chaining agents, tasks, and multi-step workflows |
| `multi-agent-orchestration` | qodex-ai/ai-agent-skills | Multi-agent coordination, delegation, and parallel execution |

### Spec

| Tool | Version | What it does |
|---|---|---|
| `specify-cli` | v0.9.5 | GitHub spec-kit CLI for writing and managing specs |

Install via:
```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v0.9.5
```

---

## Adding New Skills

Search for skills at [skills.sh](https://skills.sh/) or via CLI:

```bash
npx skills find <query>
```

Install and add to the Quick Install list above, then open a PR.

---

## Maintained by Observer Studio
