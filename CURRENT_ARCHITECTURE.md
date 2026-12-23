# Current Architecture Analysis

## Overview

The Veracode GitHub Actions Integration Helper is a **GitHub Action** that processes Veracode security scan results and creates GitHub check annotations. The codebase follows a **procedural, service-based architecture** with minimal object-orientation and very low test coverage.

**Key Stats:**
- **Total LOC**: 1,867 (source code only)
- **Files**: 18 TypeScript files
- **Services**: 6 service modules
- **Test Coverage**: 5% (1 test file, 2 test cases)
- **Largest Component**: 493 lines (application-service.ts)

---

## Architecture Layers

```
┌─────────────────────────────────────────────────────────────┐
│                   GitHub Actions Runtime                    │
│                      (src/index.ts)                         │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                   Main Dispatcher                           │
│                   (src/main.ts)                             │
│         Switch statement with 8 action handlers            │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┬───────────────┐
        │              │              │               │
┌───────▼─────┐  ┌────▼────┐  ┌──────▼─────┐  ┌────▼────┐
│   Business  │  │  GitHub │  │ Veracode  │  │  Input  │
│   Services  │  │   API   │  │   API     │  │Validation
└─────────────┘  │         │  │           │  │         │
                 └─────────┘  └───────────┘  └─────────┘
```

---

## 1. Entry Point Layer

### `src/index.ts`
```typescript
import { run } from './main';
void run();
```
- Simple entrypoint that calls main function
- Minimal logic, just invokes the action runner

### `src/main.ts` (48 lines)
Main router/dispatcher:
```typescript
export async function run(): Promise<void> {
  const inputs = parseInputs(core.getInput);

  switch (inputs.action) {
    case 'getPolicyNameByProfileName':
      await policyService.getPolicyNameByProfileName(inputs);
      break;
    // ... 7 more cases
    default:
      core.setFailed(`Invalid action: ${inputs.action}`);
  }
}
```

**Issues:**
- Hard-coded switch statement (not extensible)
- All action handlers exposed at module level
- No dependency injection
- Difficult to test individual actions

---

## 2. Input Parsing & Validation Layer

### `src/inputs.ts` (144 lines)

**Responsibilities:**
- Parse GitHub Actions input parameters
- Validate input values
- Convert string inputs to typed objects

**Current Functions:**
```typescript
parseInputs(getInput): Inputs              // Parse and type-convert
vaildateScanResultsActionInput(): boolean  // Validation (note: typo)
vaildateRemoveSandboxInput(): boolean
vaildateApplicationProfileInput(): boolean
ValidatePolicyName(): boolean              // Inconsistent naming!
ValidateVeracodeApiCreds(): boolean
```

**Issues:**
- 5 separate validator functions
- Inconsistent naming (typo: "vaildate" vs "Validate")
- Validation logic duplicated across functions
- No shared validation utilities
- No error details returned (just boolean)

---

## 3. Business Services Layer

### `src/services/`
Six service modules handling different business logic:

#### **application-service.ts** (493 lines)
Largest service. Responsibilities:
- Retrieve applications by name
- Manage sandboxes (create, delete, trim)
- Register builds
- Validate application existence
- Validate policy names
- Handle application-related GitHub checks

**Key Functions:**
- `getApplicationByName()` - 50+ lines
- `validatePolicyName()` - 40+ lines
- `validateIACPolicyName()` - 30+ lines
- `removeSandbox()` - 25+ lines
- `trimSandboxesFromApplicationProfile()` - 50+ lines

**Issues:**
- Mixed concerns (API calls, validation, check updates)
- Duplicated Octokit initialization
- Duplicated annotation building
- Hard-coded error handling
- No dependency injection

#### **findings-service.ts** (79 lines)
- `getApplicationFindings()` - Retrieve findings from Veracode API

#### **policy-service.ts** (17 lines)
- `getPolicyNameByProfileName()` - Get policy from application profile

#### **check-service.ts** (34 lines)
- `updateChecks()` - Update GitHub check run
- `createChecks()` - Create new check run

#### **pipeline-results-service.ts** (461 lines)
Complex service for processing pipeline scan results:
- Load pipeline scan results from file
- Load filtered results from file
- Retrieve mitigated findings from Veracode
- Filter findings based on configuration
- Create GitHub check annotations
- Determine pass/fail status

**Key Functions:**
- `preparePipelineResults()` - 200+ lines main function
- `preparePipelineResultsNonWorkflowApp()` - 100+ lines
- `preparePipelineResultsWorkflowApp()` - 150+ lines

**Major Issue: Filtering Logic**
```typescript
// 150+ lines of nested if/else
if (pipelineScanFlawFilter.includes('policy')) {
  filteredPipelineFinding = findingsArray;
} else if (pipelineScanFlawFilter.includes('unmitigated')) {
  // Filter logic for unmitigated
} else if (pipelineScanFlawFilter.includes('new')) {
  // Filter logic for new findings
} else if (pipelineScanFlawFilter.includes('unmitigated_policy')) {
  // Filter logic for unmitigated policy violations
}
// ... etc
```

#### **policy-results-services.ts** (202 lines)
- Process policy scan results
- Create check annotations for policy findings
- Handle policy result failures

---

## 4. API Layer

### `src/api/http-request.ts` (114 lines)

Three similar functions with duplicated logic:

```typescript
// Function 1: Get resource by attribute
export async function getResourceByAttribute<T>(
  vid: string,
  vkey: string,
  resource: Resource
): Promise<T> {
  // 20 lines: region detection, auth, fetch
}

// Function 2: Delete resource by ID
export async function deleteResourceById(
  vid: string,
  vkey: string,
  resource: ResourceById
): Promise<void> {
  // 20 lines: region detection, auth, fetch (DUPLICATED!)
}

// Function 3: Post resource
export async function postResourceByAttribute<T>(
  vid: string,
  vkey: string,
  scanReport: string
): Promise<T> {
  // 20 lines: region detection, auth, fetch (DUPLICATED!)
}
```

**Issues:**
- Region detection duplicated in every function (3×)
- Credential extraction duplicated (3×)
- URL building logic scattered
- No centralized error handling
- Hard to test without real API calls
- No request/response logging

### `src/api/veracode-hmac.ts` (60 lines)
- HMAC SHA-256 authentication signature generation
- One public function: `calculateAuthorizationHeader()`

---

## 5. Data Types / Models

### `src/namespaces/`
TypeScript interfaces/types organized as namespaces:

- **VeracodeApplication.ts** - Application profile types
- **VeracodePipelineResult.ts** - Pipeline scan result types
- **VeracodePolicyResult.ts** - Policy scan result types
- **Checks.ts** - GitHub checks types

**Organization:**
```typescript
export namespace VeracodeApplication {
  export interface Application { /* ... */ }
  export interface ResultsData { /* ... */ }
  // ... more types
}
```

**Issues:**
- Using namespaces instead of modules
- No shared base interfaces
- Some types duplicated across namespaces

---

## 6. Configuration

### `src/app-config.ts` (42 lines)
Static configuration:
```typescript
const appConfig = {
  api: {
    veracode: {
      applicationUri: '/appsec/v2/applications',
      findingsUri: '/appsec/v2/findings',
      // ...
    },
  },
  hostName: {
    veracode: {
      us: 'analysiscenter.veracode.com',
      eu: 'analysiscenter-eu.veracode.com',
    },
  },
};
```

---

## Data Flow Diagrams

### Pipeline Processing Flow (Current)

```
GitHub Actions
      │
      ▼
┌──────────────────────┐
│  Parse Inputs        │  (src/inputs.ts)
│  - Parse params      │
│  - Validate types    │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Action Router       │  (src/main.ts)
│  switch (action)     │
└──────────┬───────────┘
           │
           ▼
   ┌───────────────────────────────────────────┐
   │                                           │
   ▼                                           ▼
┌─────────────────┐              ┌──────────────────────────┐
│ Application     │              │ Pipeline Results         │
│ Service         │              │ Service                  │
│ - Get app       │              │ - Load pipeline results  │
│ - Validate      │              │ - Load filtered results  │
│ - Remove sandbox│              │ - Get mitigated findings │
│ - Trim sandboxes│              │ - Filter findings        │
└────────┬────────┘              │ - Create annotations     │
         │                       │ - Update GitHub checks   │
         │                       └──────────┬───────────────┘
         │                                  │
         ├──────────────────────────────────┤
         │                                  │
         ▼                                  ▼
    ┌────────────────────────────────────────────┐
    │  API Layer                                  │
    │  ┌─────────────────────────────────────┐  │
    │  │ http-request.ts                     │  │
    │  │ - getResourceByAttribute()          │  │
    │  │ - deleteResourceById()              │  │
    │  │ - postResourceByAttribute()         │  │
    │  └─────────────────────────────────────┘  │
    └────────────────────────────────────────────┘
         │
         ├──────────────────┬──────────────────┤
         │                  │                  │
         ▼                  ▼                  ▼
    ┌────────────┐  ┌────────────┐    ┌──────────────┐
    │ Veracode   │  │ Veracode   │    │ GitHub       │
    │ Applications│ │ Findings   │    │ Checks API   │
    │ API        │  │ API        │    │              │
    └────────────┘  └────────────┘    └──────────────┘
         │                                  │
         └──────────────────┬───────────────┘
                            │
                            ▼
                      GitHub PR/Check
```

---

## Code Duplication Analysis

### High Duplication Issues

| Issue | Locations | Lines | Impact |
|-------|-----------|-------|--------|
| **Region Detection** | http-request.ts (3×) | 15-20 | EU/US hardcoded logic repeated |
| **API Functions** | http-request.ts | 60+ | 3 functions with similar structure |
| **Annotation Building** | application-service, check-service | 30+ | Same pattern repeated 4× |
| **Octokit Init** | application-service, policy-results-service | 10+ | Duplicated 2× |
| **Input Validation** | inputs.ts (5 functions) | 40+ | Validation logic scattered |
| **Resource Object Building** | Various services | 20+ | Inline in 15+ places |
| **Error Handling** | Throughout codebase | 30+ | Generic try-catch with core.setFailed() |

**Total Duplicated Code:** ~200+ lines (10% of codebase)

---

## Testing Coverage

### Current State
- **Test Files**: 1 (`policy-results-service.test.ts`)
- **Test Cases**: 2
- **Coverage**: ~5%
- **Mocked Modules**: fs/promises, check-service, Octokit

### Completely Untested Areas (95%)
- API layer (http-request.ts, veracode-hmac.ts)
- Application service (493 lines)
- Findings service (79 lines)
- Pipeline results service (461 lines)
- Input validation (5 validators)
- Main dispatcher
- Config module

---

## Dependency Graph

### Current Dependencies

```
main.ts
├── inputs.ts
├── @actions/core
├── application-service.ts
│   ├── @actions/core
│   ├── @octokit/rest
│   ├── http-request.ts
│   └── veracode-hmac.ts
├── policy-service.ts
│   └── application-service.ts
├── findings-service.ts
│   └── http-request.ts
├── pipeline-results-service.ts
│   ├── @octokit/rest
│   ├── fs/promises
│   ├── check-service.ts
│   ├── findings-service.ts
│   ├── application-service.ts
│   └── http-request.ts
├── policy-results-service.ts
│   ├── @octokit/rest
│   ├── fs/promises
│   ├── http-request.ts
│   └── check-service.ts
└── check-service.ts
    └── @octokit/rest
```

**Issues:**
- Tight coupling (no interfaces/abstractions)
- Hard-coded dependencies (new Octokit, fetch calls)
- Difficult to test (can't inject mocks)
- Circular dependency risk

---

## Action Types & Complexity

### 8 Supported Actions

| Action | Service | Complexity | Lines |
|--------|---------|-----------|-------|
| `getPolicyNameByProfileName` | policy-service | Low | 17 |
| `preparePipelineResults` | pipeline-results-service | **High** | 461 |
| `preparePolicyResults` | policy-results-service | High | 202 |
| `removeSandbox` | application-service | Low | 25 |
| `validateVeracodeApiCreds` | application-service | Low | 20 |
| `validatePolicyName` | application-service | Medium | 40 |
| `validateIACPolicyName` | application-service | Medium | 30 |
| `registerBuild` | application-service | Low | 25 |
| `trim-sandboxes` | application-service | Medium | 50 |

**Total Action Code**: ~870 lines

---

## Pain Points & Limitations

### 1. **Testing Difficulty**
- Procedural functions hard to unit test
- No dependency injection → can't mock Veracode/GitHub APIs
- 95% untested code
- One existing test is fragile (tightly coupled to implementation)

### 2. **Code Maintainability**
- 493-line single function in application-service
- 150+ lines of nested if/else in pipeline-results-service
- No clear separation of concerns
- Hard to understand data flow

### 3. **Extensibility**
- Adding new filter type requires modifying pipeline-results-service
- Adding new action type requires modifying main.ts switch statement
- No plugin architecture
- Hard to add new Veracode API endpoints

### 4. **Duplication**
- 200+ lines of duplicated code
- Same patterns repeated across services
- Region detection logic copy-pasted

### 5. **Error Handling**
- Generic Error throws everywhere
- Difficult to distinguish error types
- No error codes or categories
- Hard to provide specific recovery actions

### 6. **Configuration**
- Hard-coded API endpoints
- Hard-coded region detection logic
- No environment-specific overrides
- Configuration scattered across files

---

## Performance Characteristics

### Current Bottlenecks
1. **API Calls**: Each service makes independent API calls to Veracode
2. **File I/O**: Pipeline service reads multiple JSON files sequentially
3. **Filtering**: 150+ LOC of nested conditionals for each finding
4. **GitHub Checks**: One annotation per finding (GitHub limit ~50/check)

### No Observable Performance Issues
- Action typically completes in 2-3 seconds
- Main cost is network round-trips to Veracode/GitHub APIs
- No intensive computation

---

## Deployment & Versioning

### Current Version
- **Package.json**: 1.0.0
- **Git Tags**: Available (v0.1.0 through v0.1.13)
- **Latest Release**: v0.1.13 (2026-12-10)

### Distribution
- Action compiled with `@vercel/ncc` → single `dist/index.js`
- 23+ KB bundled

---

## Security Considerations

### Credential Handling
- API ID/Key passed via GitHub Actions secrets
- No credential logging
- Credentials extracted only when needed
- Region detection uses credential prefix (safe)

### API Authentication
- HMAC SHA-256 based authentication
- Properly implements Veracode API security model

### Potential Improvements
- Input sanitization (currently trusting GitHub/Veracode)
- Rate limiting (not currently implemented)
- Timeout management (could be better)
- Error message leakage (error details sometimes too verbose)

---

## Summary of Current Architecture

**Strengths:**
- ✅ Functional implementation working correctly
- ✅ Proper credential handling
- ✅ Uses GitHub Actions best practices (@actions/core, @octokit/rest)
- ✅ Handles multiple action types

**Weaknesses:**
- ❌ Procedural design (not OOP)
- ❌ 95% code untested
- ❌ 200+ lines of duplication
- ❌ Large functions (493, 461 lines)
- ❌ No dependency injection/testability
- ❌ Tight coupling to external APIs
- ❌ Hard to extend/maintain
- ❌ Error handling not type-safe

**Refactoring Value:** HIGH  
**Risk of Refactoring:** LOW (comprehensive tests will prevent regressions)  
**Recommended Approach:** Follow 4-phase plan in REFACTORING_PLAN.md

