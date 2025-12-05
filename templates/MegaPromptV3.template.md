# MegaPromptV3 Template

> Version: 3.0.0  
> Generated: {{TIMESTAMP}}  
> Feature ID: {{FEATURE_ID}}

---

## CONTEXT

**Project Type**: Modern TypeScript web application with React frontend and Express backend.

**Current State**: {{CURRENT_STATE_DESCRIPTION}}

**Technical Stack**:
- Frontend: React 18 + TypeScript
- Backend: Express.js + TypeScript
- Database: PostgreSQL with Drizzle ORM
- Styling: Tailwind CSS
- Testing: Vitest + Playwright

**Related Modules**:
{{#each AFFECTED_MODULES}}
- {{this}}
{{/each}}

---

## OBJECTIVE

**Primary Goal**: {{PRIMARY_OBJECTIVE}}

**Deliverables**:
{{#each DELIVERABLES}}
{{@index}}. {{this}}
{{/each}}

**Out of Scope**:
{{#each OUT_OF_SCOPE}}
- {{this}}
{{/each}}

---

## CONSTRAINTS

### Allowed Files (ONLY modify these):
```
{{#each ALLOWED_FILES}}
{{this}}
{{/each}}
```

### Forbidden Files (NEVER modify):
```
.env
.env.local
package.json
automation/testing/test_seed_config.json
automation/workflows/*
{{#each ADDITIONAL_FORBIDDEN_FILES}}
{{this}}
{{/each}}
```

### Naming Standards:

| Element | Convention | Example |
|---------|------------|---------|
| Components | PascalCase | `UserProfile.tsx` |
| Hooks | camelCase with 'use' prefix | `useAuth.ts` |
| Functions | camelCase, verb prefix | `getUserById()` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_RETRIES` |
| Files (pages) | kebab-case | `user-profile.tsx` |
| Types/Interfaces | PascalCase | `User`, `ApiResponse` |
| CSS classes | kebab-case | `user-profile-card` |
| Database tables | snake_case, plural | `user_profiles` |
| Database columns | snake_case | `created_at` |

### Architecture Rules:
1. Components in `src/components/` cannot import from `server/`
2. Hooks in `src/hooks/` can only import from `src/lib/` and `src/types/`
3. Server routes must use middleware for auth-protected endpoints
4. All database operations go through models in `server/models/`
5. Use Zod schemas for all input validation

### Security Rules:
1. Never hardcode credentials or secrets
2. Always sanitize user inputs
3. Use parameterized queries (enforced by ORM)
4. Protected routes require authentication middleware
5. Passwords must use bcrypt hashing

---

## IMPLEMENTATION REQUIREMENTS

### Step 1: {{STEP_1_TITLE}}
{{STEP_1_DESCRIPTION}}

**Files to create/modify**:
{{#each STEP_1_FILES}}
- `{{this}}`
{{/each}}

**Code hints**:
```typescript
{{STEP_1_CODE_HINTS}}
```

### Step 2: {{STEP_2_TITLE}}
{{STEP_2_DESCRIPTION}}

**Files to create/modify**:
{{#each STEP_2_FILES}}
- `{{this}}`
{{/each}}

### Step N: ...
(Continue for all steps)

### Migration Requirements (if applicable):
{{#if MIGRATIONS_REQUIRED}}
**Migration needed**: Yes

**Description**: {{MIGRATION_DESCRIPTION}}

**SQL/Drizzle Schema**:
```typescript
{{MIGRATION_CODE}}
```

**Run command**: `npm run db:migrate`
{{else}}
**Migration needed**: No
{{/if}}

---

## TEST REQUIREMENTS

### Test Accounts (USE ONLY THESE):

| Role | Email | Purpose |
|------|-------|---------|
| Admin | test-admin@example.com | Admin functionality testing |
| User | test-user@example.com | Standard user flow testing |
| Guest | test-guest@example.com | Limited access testing |

**Password Access**: Use environment variables `TEST_ADMIN_PASSWORD`, `TEST_USER_PASSWORD`, `TEST_GUEST_PASSWORD`

**CRITICAL**: 
- NEVER create new test users
- NEVER hardcode passwords
- ALWAYS use these exact email addresses

### Required Tests:

#### Unit Tests
{{#each UNIT_TESTS}}
- **{{this.description}}**
  - File: `{{this.file}}`
  - Assertions: {{this.assertions}}
{{/each}}

#### Integration Tests
{{#each INTEGRATION_TESTS}}
- **{{this.description}}**
  - File: `{{this.file}}`
  - Endpoints: {{this.endpoints}}
{{/each}}

#### E2E Tests
{{#each E2E_TESTS}}
- **{{this.description}}**
  - File: `{{this.file}}`
  - User flow: {{this.flow}}
{{/each}}

**Coverage Target**: {{COVERAGE_TARGET}}%

---

## VALIDATION CHECKLIST

Before completing, verify:

- [ ] All files created are in the Allowed Files list
- [ ] No Forbidden Files were modified
- [ ] Naming conventions followed for all new code
- [ ] TypeScript strict mode passes (`npm run typecheck`)
- [ ] ESLint passes (`npm run lint`)
- [ ] All tests pass (`npm test`)
- [ ] Test accounts used correctly (no new users created)
- [ ] Authentication middleware on protected routes
- [ ] Input validation with Zod schemas
- [ ] Error handling implemented
- [ ] No console.log statements in production code
- [ ] Database migrations run successfully (if applicable)

### Acceptance Criteria:
{{#each ACCEPTANCE_CRITERIA}}
- [ ] {{this}}
{{/each}}

---

## OUTPUT FORMAT

Provide:
1. **File changes as diffs** showing exact modifications
2. **Complete new files** with full content
3. **Migration files** if database changes needed
4. **Test files** for all new functionality
5. **Summary** of changes made

Structure output as:
```
### Modified: path/to/file.ts
[diff or full content]

### Created: path/to/new-file.ts
[full content]

### Migration: database/migrations/YYYYMMDDHHMMSS_description.ts
[migration content]

### Test: tests/unit/feature.test.ts
[test content]

### Summary
- Created X files
- Modified Y files
- Added Z tests
- Migration: [yes/no]
```

---

## REFERENCE SNIPPETS

### File Tree (relevant portion):
```json
{{FILE_TREE_SNIPPET}}
```

### Module Relationships:
```json
{{RELATIONSHIPS_SNIPPET}}
```

### Existing Patterns to Follow:
```typescript
{{PATTERN_EXAMPLES}}
```

---

**END OF MEGAPROMPT**

Execute this implementation following all constraints. Do not deviate from the allowed file list. Use only the specified test accounts.
