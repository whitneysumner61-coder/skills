# CLAUDE.md

This file provides guidance for AI assistants working with the Anthropic Skills repository.

## Repository Overview

This repository contains **example skills** that demonstrate Claude's skills system. Skills are modular packages of instructions, scripts, and resources that Claude loads dynamically to improve performance on specialized tasks.

**Key Links:**
- [What are skills?](https://support.claude.com/en/articles/12512176-what-are-skills)
- [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [Creating custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)

## Directory Structure

```
skills/
├── CLAUDE.md                    # This file
├── README.md                    # Public documentation
├── agent_skills_spec.md         # Official skill specification (v1.0)
├── template-skill/              # Minimal skill template
├── skill-creator/               # Meta-skill for creating new skills
│   └── scripts/
│       ├── init_skill.py        # Initialize new skill directories
│       └── package_skill.py     # Package skills for distribution
├── document-skills/             # Production document skills (proprietary)
│   ├── pdf/                     # PDF manipulation
│   ├── docx/                    # Word documents
│   ├── xlsx/                    # Excel spreadsheets
│   └── pptx/                    # PowerPoint presentations
├── .claude-plugin/
│   └── marketplace.json         # Claude Code plugin configuration
└── [example-skills]/            # Open source example skills
    ├── algorithmic-art/
    ├── artifacts-builder/
    ├── brand-guidelines/
    ├── canvas-design/
    ├── frontend-design/
    ├── internal-comms/
    ├── mcp-builder/
    ├── slack-gif-creator/
    ├── theme-factory/
    └── webapp-testing/
```

## Skill Architecture

### Required Structure

Every skill must have this minimal structure:

```
skill-name/
└── SKILL.md          # Required entrypoint
```

### SKILL.md Format

```markdown
---
name: skill-name
description: Description of what the skill does and when to use it.
license: Optional license reference
allowed-tools: [optional list of pre-approved tools]
metadata:
  custom-key: custom-value
---

# Skill Title

[Markdown instructions that Claude follows when this skill is active]
```

**Required YAML fields:**
- `name`: Hyphen-case identifier (lowercase alphanumeric + hyphens, max 40 chars)
- `description`: Complete explanation of what the skill does and when to use it (third person)

**Optional YAML fields:**
- `license`: License reference (name or filename)
- `allowed-tools`: List of pre-approved tools (Claude Code only)
- `metadata`: Custom key-value pairs for additional properties

### Optional Resource Directories

```
skill-name/
├── SKILL.md
├── scripts/          # Executable code (Python/Bash)
├── references/       # Documentation to load into context
├── assets/           # Files used in output (templates, fonts, images)
└── templates/        # Boilerplate files
```

**scripts/**: For deterministic, reusable code. May be executed without loading into context.

**references/**: Documentation Claude should reference while working. Loaded on-demand.

**assets/**: Files used in output (templates, images, fonts). Not loaded into context.

## Writing Conventions

### Writing Style

- Use **imperative/infinitive form** (verb-first instructions)
- Write in third person for descriptions ("This skill should be used when...")
- Focus on procedural knowledge and non-obvious information
- Keep SKILL.md concise; move detailed content to references/

### Progressive Disclosure

Skills use three-level loading for context efficiency:
1. **Metadata** (~100 words) - Always in context
2. **SKILL.md body** (<5k words) - When skill triggers
3. **Bundled resources** (unlimited) - As needed by Claude

### Quality Guidelines

- **Metadata quality**: name + description determine when Claude uses the skill
- **Avoid redundancy**: Information should live in either SKILL.md or references, not both
- **Leave creative space**: Be specific about direction but allow implementation flexibility
- **Emphasize craftsmanship**: For creative skills, stress high-quality output

## Creating New Skills

### Using the Initializer Script

```bash
python skill-creator/scripts/init_skill.py <skill-name> --path <output-directory>
```

Example:
```bash
python skill-creator/scripts/init_skill.py my-new-skill --path ./
```

This creates:
- SKILL.md with TODO placeholders
- Example scripts/, references/, and assets/ directories

### Packaging Skills

```bash
python skill-creator/scripts/package_skill.py <path/to/skill-folder>
```

The packaging script validates the skill and creates a distributable zip file.

## Licensing

- **Example skills** (root directory): Apache 2.0 (open source)
- **Document skills** (document-skills/): Proprietary (source-available, not open source)

Each skill directory contains its own LICENSE.txt file.

## Claude Code Integration

This repository is configured as a Claude Code plugin marketplace:

```bash
/plugin marketplace add anthropics/skills
```

**Plugin packages:**
- `document-skills` - PDF, DOCX, XLSX, PPTX capabilities
- `example-skills` - All example skills

## Skill Categories

### Creative & Design
- `algorithmic-art` - p5.js generative art with seeded randomness
- `canvas-design` - Visual art in PNG/PDF formats
- `frontend-design` - Distinctive, production-grade frontend interfaces
- `slack-gif-creator` - Animated GIFs optimized for Slack

### Development & Technical
- `artifacts-builder` - React/Tailwind/shadcn HTML artifacts for claude.ai
- `mcp-builder` - MCP server development (Python FastMCP, TypeScript SDK)
- `webapp-testing` - Playwright testing for local web applications

### Enterprise & Communication
- `brand-guidelines` - Anthropic brand colors and typography
- `internal-comms` - Status reports, newsletters, FAQs
- `theme-factory` - Professional themes for artifacts

### Meta Skills
- `skill-creator` - Guide for creating effective skills
- `template-skill` - Basic starting template

## Common Patterns

### Workflow-Based Skills
For sequential processes with clear step-by-step procedures.
Example: document-skills/docx/ with reading → creating → editing workflow

### Task-Based Skills
For tool collections offering different operations.
Example: document-skills/pdf/ with merge, split, extract operations

### Reference/Guidelines Skills
For standards, specifications, or brand guidelines.
Example: brand-guidelines/ with colors, typography, features

### Capabilities-Based Skills
For integrated systems with multiple interrelated features.
Example: mcp-builder/ with phases for research, implementation, review

## Best Practices for AI Assistants

1. **Read existing skills** before creating new ones to understand patterns
2. **Use init_skill.py** to create new skills (don't create from scratch)
3. **Keep SKILL.md lean** - move detailed content to references/
4. **Test skills** before packaging for distribution
5. **Follow the naming convention** - hyphen-case, lowercase, matching directory name
6. **Write descriptive descriptions** - they determine when Claude uses the skill
7. **Delete unused example files** - not every skill needs all resource types
8. **Reference bundled resources** in SKILL.md so Claude knows they exist
