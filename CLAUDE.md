# CLAUDE.md - AI Assistant Guide for the Learning Repository

> **Last Updated:** 2025-11-27
> **Repository:** kindsheep/learning
> **Purpose:** Learning and experimentation repository

## 📋 Table of Contents

- [Repository Overview](#repository-overview)
- [Codebase Structure](#codebase-structure)
- [Development Workflows](#development-workflows)
- [AI Assistant Conventions](#ai-assistant-conventions)
- [Git Practices](#git-practices)
- [Documentation Standards](#documentation-standards)
- [Code Quality Guidelines](#code-quality-guidelines)

---

## Repository Overview

### Purpose
This is a **learning and experimentation repository** designed for:
- Exploring new technologies and frameworks
- Prototyping ideas and concepts
- Educational projects and tutorials
- Code experiments and proof-of-concepts

### Current State
- **Status:** Minimal/Starter repository
- **Technologies:** To be determined based on learning objectives
- **Structure:** Flexible, organized by project/topic

### Key Characteristics
- **Experimentation-focused:** Code may be exploratory and not production-ready
- **Multi-topic:** May contain various unrelated projects and experiments
- **Learning-oriented:** Documentation should explain concepts and decisions

---

## Codebase Structure

### Recommended Organization

```
/learning
├── README.md                 # Repository overview and index
├── CLAUDE.md                # This file - AI assistant guide
├── .gitignore               # Git ignore patterns
│
├── projects/                # Individual learning projects
│   ├── project-name/
│   │   ├── README.md       # Project-specific documentation
│   │   ├── src/            # Source code
│   │   ├── tests/          # Tests (if applicable)
│   │   └── docs/           # Additional documentation
│   └── ...
│
├── tutorials/               # Tutorial follow-alongs
│   ├── tutorial-name/
│   └── ...
│
├── experiments/             # Quick experiments and POCs
│   ├── experiment-name/
│   └── ...
│
├── notes/                   # Learning notes and documentation
│   ├── topic-name.md
│   └── ...
│
└── resources/              # Shared resources, configs, utilities
    ├── templates/
    └── snippets/
```

### Directory Guidelines

1. **projects/** - For substantial learning projects with clear scope
   - Each project should be self-contained
   - Include README.md explaining the project goal and learnings
   - Follow best practices appropriate to the technology

2. **tutorials/** - For following along with tutorials or courses
   - Reference the original tutorial/course
   - Include notes on deviations or learnings
   - Preserve tutorial structure for reference

3. **experiments/** - For quick tests and proof-of-concepts
   - Minimal structure, focus on speed
   - Include brief explanation of what's being tested
   - May not follow strict conventions

4. **notes/** - For markdown notes and documentation
   - Organize by topic or technology
   - Include references and sources
   - Update as learning progresses

5. **resources/** - For shared utilities and configurations
   - Reusable code snippets
   - Common configurations
   - Templates for new projects

---

## Development Workflows

### Starting a New Learning Project

1. **Determine Category:** Decide if it's a project, tutorial, or experiment
2. **Create Structure:** Use appropriate directory structure
3. **Initialize Documentation:** Create README.md with:
   - Project goal/learning objective
   - Technologies being explored
   - Setup instructions
   - Current status and next steps
4. **Add Dependencies:** Set up package managers as needed
5. **Update Main README:** Add project to repository index

### Working on Existing Projects

1. **Read Documentation First:** Always check project README and notes
2. **Understand Context:** Review commit history and current state
3. **Maintain Style:** Follow existing patterns within each project
4. **Document Changes:** Update README with new learnings
5. **Keep It Clean:** Don't mix unrelated changes

### Git Branch Strategy

- **Main Branch:** `main` - stable, documented work
- **Feature Branches:** `claude/<descriptive-name>-<session-id>` - active development
- **Experiment Branches:** Optional for risky experiments

---

## AI Assistant Conventions

### Core Principles

1. **Explain, Don't Just Code:** This is a learning repository
   - Explain WHY, not just WHAT
   - Provide context and rationale
   - Reference documentation and best practices

2. **Document as You Go:**
   - Add comments explaining non-obvious logic
   - Update README files with learnings
   - Create notes for complex concepts

3. **Prioritize Learning Over Perfection:**
   - Focus on understanding over optimization
   - It's OK to have experimental/rough code
   - But distinguish between "learning code" and "good practice"

4. **Suggest Improvements:**
   - Point out better approaches
   - Explain tradeoffs
   - Provide resources for deeper learning

### When Reading Code

- **Analyze and Explain:** Help understand what code does and why
- **Identify Patterns:** Point out common patterns and anti-patterns
- **Suggest Resources:** Recommend documentation or learning materials
- **Check Understanding:** Ask clarifying questions about intent

### When Writing Code

- **Start with Plan:** Outline approach before implementing
- **Use TodoWrite:** Track multi-step tasks
- **Add Educational Comments:** Explain concepts, not just mechanics
- **Follow Project Style:** Match existing conventions within each project
- **Include Examples:** Demonstrate usage where helpful

### When Modifying Code

- **Preserve Learning Context:** Don't remove educational comments
- **Explain Changes:** Document why changes improve the code
- **Maintain History:** Keep commit messages informative
- **Update Documentation:** Reflect changes in README/notes

### Technology-Specific Guidelines

As projects using specific technologies are added, create:
- `notes/technology-name-conventions.md` - Conventions for that tech
- Update this file to reference technology-specific guides

---

## Git Practices

### Commit Messages

Format: `[category] brief description`

**Categories:**
- `[learn]` - New learning project or tutorial
- `[feat]` - New feature or functionality
- `[fix]` - Bug fixes or corrections
- `[docs]` - Documentation updates
- `[experiment]` - Experimental changes
- `[refactor]` - Code improvements
- `[setup]` - Configuration and tooling

**Examples:**
```
[learn] Add Python basics tutorial project
[feat] Implement authentication in Express app
[docs] Update React project README with learnings
[experiment] Test WebSocket implementation approach
```

### Branching

- Create feature branch: `claude/<topic>-<session-id>`
- Push regularly to track progress
- Merge to main when learning objective is complete

### Push/Pull Protocol

```bash
# Push with branch tracking
git push -u origin <branch-name>

# Fetch specific branch
git fetch origin <branch-name>

# Pull with explicit branch
git pull origin <branch-name>
```

**Retry Logic:** For network failures, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

---

## Documentation Standards

### README.md Structure

Every project should have a README.md with:

```markdown
# Project Name

## Learning Objective
What are you trying to learn or explore?

## Technologies
- List technologies/frameworks/libraries used

## Setup
How to run the project

## Current Status
- [x] Completed tasks
- [ ] In progress
- [ ] Planned next steps

## Key Learnings
- Important concepts discovered
- Gotchas and pitfalls
- Resources that helped

## Notes
Additional context, decisions, questions
```

### Code Comments

**DO:**
- Explain WHY something is done a certain way
- Document learning insights
- Note alternative approaches considered
- Link to relevant documentation/resources

**DON'T:**
- State the obvious (what the code does)
- Add comments just for line count
- Leave outdated comments

### Learning Notes

Create notes in `notes/` directory:
- Use markdown format
- Include code examples
- Link to external resources
- Tag with topics for searchability
- Update as understanding evolves

---

## Code Quality Guidelines

### Learning vs. Production Code

**Learning Code (default):**
- Focus on clarity and understanding
- Verbose is OK if it aids learning
- Experiment freely
- Document thought process

**Production-Quality Code (when specified):**
- Follow industry best practices
- Add proper error handling
- Include comprehensive tests
- Optimize performance
- Complete documentation

### When to Prioritize Quality

Even in learning code, maintain quality for:
- **Security:** Never commit credentials, use environment variables
- **Safety:** Don't write destructive code without safeguards
- **Dependencies:** Keep dependencies updated, avoid vulnerable packages
- **Git Hygiene:** Don't commit sensitive data or large binaries

### Testing Approach

- **Experiments:** Testing optional
- **Tutorials:** Follow tutorial's testing approach
- **Projects:** Include tests for core functionality
- **Production Practice:** Write tests first (TDD) when practicing professional development

---

## File and Folder Naming

### Conventions

- **Directories:** `kebab-case` (e.g., `my-project-name`)
- **Code Files:** Follow language conventions
  - JavaScript/TypeScript: `camelCase.js` or `PascalCase.tsx`
  - Python: `snake_case.py`
  - Java: `PascalCase.java`
  - etc.
- **Documentation:** `kebab-case.md` or `UPPERCASE.md` for important docs
- **Config Files:** Follow tool conventions (`.eslintrc.json`, `tsconfig.json`)

---

## Working with Dependencies

### Installation

When adding dependencies to a project:
1. Document WHY the dependency is needed
2. Check for security vulnerabilities
3. Update project README with new dependencies
4. Commit lock files (`package-lock.json`, `requirements.txt`, etc.)

### Updates

- Keep learning projects up-to-date when actively working on them
- Note breaking changes in README
- Don't update dependencies in archived/completed projects without reason

---

## Repository Maintenance

### Regular Tasks

- **Update CLAUDE.md:** When patterns or conventions change
- **Clean Up:** Archive or remove failed/abandoned experiments
- **Document:** Capture key learnings in notes/
- **Index:** Keep main README.md updated with project list
- **Review:** Periodically review old projects for new insights

### Archiving Projects

When a learning project is complete:
1. Mark status as "Completed" in README
2. Document final learnings
3. Consider extracting reusable code to resources/
4. Update main repository index

---

## AI Assistant Quick Reference

### Before Making Changes

- [ ] Read relevant README files
- [ ] Check existing code patterns
- [ ] Understand learning objective
- [ ] Plan approach with TodoWrite (for complex tasks)

### While Working

- [ ] Explain concepts and decisions
- [ ] Add educational comments
- [ ] Update documentation
- [ ] Commit incrementally with clear messages

### After Completing Work

- [ ] Update project README
- [ ] Document key learnings
- [ ] Update main repository index
- [ ] Push changes to feature branch
- [ ] Mark todos as complete

### Communication Style

- **Be Educational:** Explain concepts, don't just execute
- **Be Encouraging:** Support learning process
- **Be Thorough:** Provide context and resources
- **Be Clear:** Avoid jargon without explanation
- **Be Honest:** Acknowledge complexity and unknowns

---

## Resources and References

### This Repository

- **Main README:** `/README.md` - Repository index
- **This Guide:** `/CLAUDE.md` - AI assistant conventions
- **Notes:** `/notes/` - Topic-specific learning notes
- **Projects:** `/projects/` - Individual learning projects

### External Resources

As external resources become relevant, document them here:
- Official documentation links
- Helpful tutorials
- Community resources
- Reference implementations

---

## Questions and Clarifications

When uncertain:

1. **Ask the User:** Don't assume learning objectives
2. **Research First:** Check existing notes and documentation
3. **Explain Options:** Present alternatives with tradeoffs
4. **Document Decisions:** Record why a particular path was chosen

---

## Changelog

### 2025-11-27
- Initial CLAUDE.md creation
- Established repository structure conventions
- Defined AI assistant guidelines
- Set up documentation standards

---

**Remember:** This is a learning repository. The goal is understanding, not perfection. Make mistakes, experiment, document, and learn!
