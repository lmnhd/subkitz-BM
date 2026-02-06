# Project Design Record (PDR) - subkitz-BM

**Last Updated:** 2026-02-05  
**Project Status:** Cloned from GitHub, Infrastructure Setup Complete  
**Framework:** Next.js with TypeScript  
**Primary Stack:** React, GraphQL, AWS Amplify, AWS CDK

---

## 1. Project Overview

**subkitz-BM** is a Next.js application integrating AWS services (Amplify, AppSync GraphQL, S3, CDK). This is a major version rebuild with complete modifications to the original application. The project includes AudioWorklet implementations, GraphQL API integration, and AWS infrastructure-as-code tooling. 

**Purpose:** [To be verified from existing code context]  
**Key Technology:** Next.js 14+, TypeScript, GraphQL, AWS Amplify, AWS CDK, Tailwind CSS

---

## 2. Core Objectives

- [ ] Understand existing codebase structure and purpose
- [ ] Maintain GraphQL API integration with AWS AppSync
- [ ] Ensure AudioWorklet implementations function correctly
- [ ] Support AWS S3 and infrastructure management via CDK
- [ ] Preserve Tailwind CSS styling consistency
- [ ] Extend features while maintaining code quality standards

---

## 3. Technical Stack

| Component | Technology | Notes |
|-----------|-----------|-------|
| **Framework** | Next.js (App Router) | Modern React with server-side capabilities |
| **Language** | TypeScript | Strict mode enabled |
| **Styling** | Tailwind CSS | Utility-first CSS framework |
| **API** | GraphQL (AWS AppSync) | Configured in `amplifyconfiguration.json` |
| **Backend** | AWS Amplify | Backend services & authentication |
| **Infrastructure** | AWS CDK | Infrastructure-as-code management |
| **Package Manager** | npm | Specified in package.json |
| **Database** | TBD (see Amplify config) | GraphQL schema suggests DynamoDB or RDS |
| **Storage** | AWS S3 | Samples in S3Samples/ directory |
| **State Management** | React Context / RSC | To be confirmed from existing patterns |

---

## 4. Architecture Overview

### Directory Structure

```
app/                      ← Next.js App Router (pages/layouts)
src/
  ├── components/         ← React components (page & reusable)
  ├── lib/
  │   ├── types/          ← TypeScript type definitions
  │   ├── hooks/          ← Custom React hooks
  │   └── utils/          ← Utility functions
  ├── server/             ← Server-side logic, RSC
  └── storage/            ← Client-side state (Context, Zustand, etc.)
GQL/                      ← GraphQL queries/mutations/subscriptions
ADMINISTRATION/           ← Admin tooling & utilities
public/                   ← Static assets
hello-cdk/                ← CDK infrastructure code
multistack/               ← Multi-stack CDK configurations
S3Samples/                ← S3 integration examples
app-cn/                   ← Possibly China-specific app variant
art/                      ← Design assets / artwork
```

### Data Flow

1. **Client Requests** → Next.js App Router pages in `app/`
2. **Components** use hooks from `src/lib/hooks/`
3. **GraphQL Queries** execute via AppSync (configured in `amplifyconfiguration.json`)
4. **Server Functions** in `src/server/` handle RSC logic
5. **AWS Services** (Amplify, S3, DynamoDB/RDS) provide backend resources

### Key Integrations

- **AWS Amplify:** Backend configuration & services
- **AWS AppSync GraphQL:** Real-time API with schema in `GQL/`
- **AWS CDK:** Infrastructure management in `hello-cdk/` and `multistack/`
- **Tailwind CSS:** Design system tokens in `tailwind.config.js`

---

## 5. Data Models

### GraphQL Schema
- **Location:** `GQL/` directory
- **Configuration:** `amplifyconfiguration.json`, `.graphqlconfig.yml`
- **Status:** Requires review of existing schema for full documentation

### Key Entities (To be documented)
- [ ] User data model
- [ ] Content/Item data model (GraphQL schema-dependent)
- [ ] Relationships and associations
- [ ] Real-time subscriptions (if AppSync subscriptions are used)

---

## 6. API Structure

### GraphQL Endpoints
- **Endpoint:** Configured in `amplifyconfiguration.json`
- **Authentication:** Amplify Auth (configured)
- **Subscriptions:** Real-time updates via AppSync
- **Schema Location:** `GQL/` directory

### Queries & Mutations (To be documented from GQL/)
- [ ] List of key queries
- [ ] List of key mutations
- [ ] Subscription patterns
- [ ] Error handling strategies

### REST API (if any)
- [ ] Review `src/server/` for API route handlers
- [ ] Document endpoint patterns
- [ ] Specify response formats

---

## 7. Infrastructure & Deployment

### AWS Amplify Configuration
- **File:** `amplifyconfiguration.json`
- **Services Enabled:** [Review configuration file]
- **Environments:** Likely development, staging, production

### AWS CDK Infrastructure
- **Location:** `hello-cdk/`, `multistack/`
- **Stacks:** [Document stack organization]
- **Resources:** [List created AWS resources]

### Deployment Workflow
- [ ] Amplify hosting configuration
- [ ] Build process integration
- [ ] Environment-specific deployments
- [ ] Production safety checks

---

## 8. Development Workflow

### Setup Steps (For New Developers)
1. Clone the repository
2. Run `npm install` (dependencies already in package.json)
3. Configure `.env.local` with Amplify credentials
4. Run `npm run dev` to start Next.js development server
5. Verify GraphQL connection to AppSync

### Key Commands
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run lint         # Run ESLint
npm run amplify:*    # Amplify-specific commands
npm run cdk:*        # CDK-specific commands
```

### Git Workflow
- **Before major changes:** `git add . ; git commit -m "checkpoint: before [description]"`
- **Feature branches:** Create descriptive branch names (not provided in current setup)
- **Commits:** Use clear, concise commit messages
- **Push strategy:** Regular commits, no force pushes

---

## 9. Known Constraints & Considerations

### Technical Constraints
- [ ] AudioWorklet implementation requires modern browser APIs (review browser support)
- [ ] AWS Amplify requires AWS credentials in `.env.local`
- [ ] GraphQL schema must match AppSync configuration
- [ ] TypeScript strict mode enforces type safety (no `any` allowed without justification)

### Architecture Decisions
- [ ] Next.js App Router (not Pages Router)
- [ ] TypeScript for type safety across codebase
- [ ] Tailwind CSS for styling consistency
- [ ] AWS-native services (Amplify, AppSync, S3, CDK)

### Environmental Factors
- [ ] Development environment relies on AWS credentials
- [ ] GraphQL schema must be kept in sync with AppSync backend
- [ ] S3 access requires proper IAM permissions

---

## 10. Roadmap & Key Milestones

- [x] Project cloned from GitHub
- [x] Infrastructure setup (`.github/`, CLAUDE.md, PDR.md)
- [ ] Code review & documentation of existing implementation
- [ ] Feature expansion based on project purpose
- [ ] Performance optimization (especially AudioWorklet implementation)
- [ ] Testing infrastructure setup (unit, integration, e2e)
- [ ] Deployment pipeline refinement
- [ ] Documentation updates

---

## 11. Testing Strategy

### Unit Tests
- [ ] Location: Likely in `tests/` or co-located with source files
- [ ] Framework: Jest (common with Next.js)
- [ ] Coverage targets: [To be determined]

### Integration Tests
- [ ] GraphQL query testing
- [ ] AWS Amplify service integration
- [ ] S3 interaction testing

### E2E Tests
- [ ] Critical user paths
- [ ] AudioWorklet functionality
- [ ] Cross-browser compatibility

---

## 12. Performance Considerations

### Key Performance Areas
- **AudioWorklet:** Sub-10ms latency target (if applicable; review existing implementation)
- **GraphQL Queries:** Optimize query patterns for AppSync
- **Bundle Size:** Monitor with Next.js built-in analyzer
- **Tailwind CSS:** Ensure unused styles are purged in production builds

### Monitoring & Metrics
- [ ] Set up error tracking (Sentry, AWS CloudWatch)
- [ ] Performance monitoring (Lighthouse, Web Vitals)
- [ ] GraphQL performance metrics

---

## 13. Security & Compliance

### Authentication & Authorization
- **Auth Provider:** Amplify Auth (likely Amazon Cognito)
- **GraphQL Authorization:** AppSync authorization rules (review schema)
- **Token Management:** Automatic via Amplify SDK

### Environment & Secrets
- **Location:** `.env.local` (git-ignored)
- **Secrets:** AWS credentials, API keys in environment
- **Rotation:** Follow AWS best practices for credential rotation

### Compliance
- [ ] Data privacy considerations (GDPR, CCPA if applicable)
- [ ] Security audits and penetration testing recommendations
- [ ] Logging and audit trails (CloudWatch)

---

## 14. Next Steps

1. **Code Review Phase:**
   - Understand the original purpose and feature set
   - Document existing components and their responsibilities
   - Identify any technical debt or refactoring opportunities

2. **Documentation Phase:**
   - Update this PDR with discovered architecture details
   - Create component documentation in `src/components/`
   - Document GraphQL schema and API patterns

3. **Feature Development:**
   - Follow the architecture documented here
   - Use TypeScript strictly; avoid `any` types
   - Create git checkpoints before major changes
   - Reference design tokens in `.github/skills/brand-identity/`

4. **Testing & Quality:**
   - Establish unit test coverage
   - Set up integration tests for GraphQL
   - Implement E2E tests for critical paths

---

## 15. Project Metadata

| Field | Value |
|-------|-------|
| **Created** | 2026-02-05 |
| **Framework** | Next.js 14+ |
| **Language** | TypeScript |
| **Primary Stack** | React, GraphQL, AWS Amplify, AWS CDK |
| **Status** | Infrastructure Setup Complete |
| **Location** | `Projects-24/subkitz-BM/` |
| **Version** | BM (Major Rebuild) |
| **Workspace Integration** | Inherits master workspace standards from copilot-instructions.md |

---

## 📎 Related Documents

- `.github/copilot-instructions.md` - Development rules & workspace standards
- `CLAUDE.md` - AI agent-specific guidance
- `README.md` - Original project documentation
- `.github/skills/brand-identity/` - Design system & voice/tone
- `amplifyconfiguration.json` - AWS Amplify backend configuration
- `.graphqlconfig.yml` - GraphQL configuration

---

**Next:** Begin feature development or code review phase following this architecture outline.
