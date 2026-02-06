# Project-Specific AI Agent Rules for subkitz-BM

**Project Type:** Next.js  
**Status:** Cloned & Infrastructure Setup Complete  
**Location:** `Projects-24/subkitz-BM/`

---

## 🚀 Quick Start for Claude (Code & Direct Usage)

### Understanding the Project
- **Name:** subkitz-BM
- **Framework:** Next.js with TypeScript, Tailwind CSS
- **Stack:** React, GraphQL (configured), AWS Amplify integration, AWS CDK
- **Purpose:** [Review repo README.md for full context]
- **Key Tech:** AudioWorklets, S3 integration, GraphQL API, Tailwind styling

### Where to Find Rules
- **Workspace Standards:** `.github/copilot-instructions.md` (framework-specific + workspace-wide standards)
- **Architecture:** `PDR.md` (design decisions, data models, API structure)
- **Brand Identity:** `.github/skills/brand-identity/` (design tokens, voice/tone, UI patterns)

---

## 📋 Before You Start

1. **Read the context files:**
   - `.github/copilot-instructions.md` - Complete development rules
   - `PDR.md` - Project design record & architecture
   - `README.md` - Project overview

2. **Understand the tech stack:**
   - Next.js App Router (app/ directory structure)
   - TypeScript for type safety
   - Tailwind CSS for styling
   - GraphQL with AWS AppSync (configured)
   - AWS Amplify for backend services
   - AWS CDK for infrastructure-as-code

3. **Check environment setup:**
   - `.env.local` is present (includes starter API keys)
   - Review `package.json` for installed dependencies
   - Run `npm install` if needed (skip if already done)

---

## 🛠️ Key Development Rules

### File Organization
- `app/` - Next.js App Router pages and layouts
- `src/` - Application source code (components, lib, types, utils)
- `GQL/` - GraphQL schema and queries
- `public/` - Static assets
- `ADMINISTRATION/` - Administrative tooling
- Other directories handle AWS resources, samples, and art assets

### TypeScript Standards (Workspace-Wide)
- Always use TypeScript (no `.js` files in src/)
- Define types in `src/lib/types/` or co-located `.ts` files
- Use strict mode enabled in `tsconfig.json`
- Prefer `interface` for object shapes, `type` for unions/aliases

### Git Workflow
- **Before major changes:** Create a checkpoint: `git add . ; git commit -m "checkpoint: before [description]"`
- **After completing features:** Regular commits with clear messages
- **No force pushes** to shared branches

### PowerShell Development
- Use `;` to chain commands (not `&&`)
- Always use absolute paths
- Quote paths with spaces: `"C:\Path With Spaces"`
- No Unix commands; use PowerShell cmdlets (`Get-ChildItem`, `Test-Path`, etc.)

### API & Server Interaction
- **Server Management:** User manages all dev servers (never start/stop servers)
- **Environment:** Use `.env.local` for local development secrets
- **GraphQL:** Leverage AWS AppSync configuration (see `amplifyconfiguration.json`)

---

## 📂 Project Structure Reference

```
subkitz-test/
├── .github/
│   ├── copilot-instructions.md    ← Complete development rules
│   ├── agents/                    ← Multi-agent orchestration
│   ├── prompts/                   ← Reusable prompt templates
│   └── skills/                    ← Embedded skills (brand-identity, etc.)
├── app/                           ← Next.js App Router pages
├── src/
│   ├── components/                ← React components
│   ├── lib/
│   │   ├── types/                 ← TypeScript type definitions
│   │   ├── hooks/                 ← Custom React hooks
│   │   └── utils/                 ← Utility functions
│   ├── server/                    ← Server-side logic (RSC, API routes)
│   └── storage/                   ← Client-side state management
├── GQL/                           ← GraphQL schema & queries
├── ADMINISTRATION/                ← Admin tools & utilities
├── public/                        ← Static assets
├── PDR.md                         ← Project Design Record (architecture)
├── README.md                      ← Project overview
├── .env.local                     ← Development environment (git-ignored)
├── package.json                   ← Dependencies
├── tsconfig.json                  ← TypeScript config
├── tailwind.config.js             ← Tailwind CSS customization
├── amplifyconfiguration.json      ← AWS Amplify backend config
└── .gitignore                     ← Git ignore rules
```

---

## 🎯 Development Checklist

Before starting feature development:

- [ ] Read `.github/copilot-instructions.md`
- [ ] Review `PDR.md` for architecture & design decisions
- [ ] Check `package.json` for installed dependencies
- [ ] Confirm `.env.local` exists with starter API keys
- [ ] Run `npm install` if dependencies are not installed
- [ ] Create git checkpoint: `git add . ; git commit -m "checkpoint: before [feature]"`
- [ ] Review existing component patterns in `src/components/`
- [ ] Check GraphQL queries in `GQL/` directory

---

## 🚨 Common Patterns & Anti-Patterns

### ✅ DO
- Use TypeScript strictly (no `any` unless absolutely necessary)
- Create git checkpoints before major changes
- Follow the component structure already in place
- Use Tailwind utility classes from the configured tokens
- Reference `PDR.md` for architectural patterns
- Check the `.github/skills/brand-identity/` for design consistency

### ❌ DON'T
- Start development servers (user manages them)
- Commit `.env.local` or other secrets
- Use dynamic imports without understanding the trade-offs
- Ignore TypeScript type errors; fix them properly
- Create new top-level directories without discussing architecture
- Force push to shared branches

---

## 🔗 Related Context

- **Workspace Master Rules:** `C:\Users\cclem\Dropbox\Source\copilot-instructions.md`
- **Brand Identity Skill:** `.github/skills/brand-identity/SKILL.md`
- **Career Context:** Check `JOB/Gemini_Convo.md` for portfolio context if relevant
- **Previous Work:** Projects-25 and Projects-24 have similar infrastructure

---

## 📞 Getting Help

1. **Architecture questions?** → Check `PDR.md`
2. **Code style/standards?** → Check `.github/copilot-instructions.md`
3. **Design/brand consistency?** → Check `.github/skills/brand-identity/`
4. **AWS/GraphQL specifics?** → Check `amplifyconfiguration.json` and `GQL/` directory
5. **Existing patterns?** → Review files in `src/components/` and `app/`

---

**Status:** Infrastructure setup complete. Ready for development!  
**Last Updated:** 2026-02-05  
**Maintainer:** GitHub Copilot (Master Workspace)
