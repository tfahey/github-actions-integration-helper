# Refactoring and Testing Implementation Plan

## Executive Summary

This document outlines a 4-phase plan to refactor the Veracode GitHub Actions integration from a procedural, service-based architecture to an object-oriented design with 100% test coverage. The refactoring will improve code maintainability, testability, and reduce duplication while maintaining all existing functionality.

**Timeline**: 4 weeks  
**Current Coverage**: ~5% (1 test file, mostly untested)  
**Target Coverage**: 100%  
**Effort**: High (significant refactoring) but high-value (removes technical debt)

---

## Phase Overview

### Phase 1: Foundation (Days 1-5)
- Create API client abstraction layer
- Create custom error classes
- Establish testing infrastructure and mocks
- Foundational classes: 100% test coverage achieved

### Phase 2: Core Services (Days 6-10)
- Refactor application-service to class-based
- Refactor findings-service to class-based
- Refactor policy-service to class-based
- Each service: 100% test coverage

### Phase 3: Complex Services & Strategies (Days 11-16)
- Refactor pipeline-results-service (largest service)
- Refactor policy-results-service
- Implement filtering strategy pattern
- Implement validation strategy pattern
- Each service: 100% test coverage

### Phase 4: Integration & Validation (Days 17-20)
- Create integration tests
- Refactor check-service
- Refactor inputs validation
- Final coverage audit to 100%
- Documentation updates

---

## Success Criteria

- [ ] All services implemented as classes with dependency injection
- [ ] 100% code coverage across all source files (100 lines, 100 branches, 100 functions, 100 statements)
- [ ] All external dependencies are mockable/injectable
- [ ] No duplication of region detection, URL building, or authentication logic
- [ ] Error handling uses custom error classes, not generic Error
- [ ] Each test is atomic and can run in any order
- [ ] All tests have descriptive names indicating what is being tested
- [ ] Documentation updated with architectural diagrams and usage examples
- [ ] Existing functionality preserved (all current behavior remains the same)
- [ ] Performance characteristics maintained or improved

---

## Key Architectural Changes

### 1. Dependency Injection Pattern
**Before:**
```typescript
export async function preparePipelineResults(inputs: Inputs) {
  const octokit = new Octokit({ auth: inputs.token }); // Hard-coded
  const application = await getApplicationByName(...); // Procedural call
}
```

**After:**
```typescript
class PipelineResultsService {
  constructor(
    private apiClient: VeracodeApiClient,
    private checkService: CheckService,
    private findingsService: FindingsService,
  ) {}
  
  async prepare(inputs: Inputs): Promise<void> { /* ... */ }
}
```

**Benefits:** Testable without real API calls, explicit dependencies, easier to understand data flow

---

### 2. API Client Abstraction
**Before:** Duplicated region detection, URL building, auth in every function

**After:** Single `VeracodeApiClient` class with:
- Region detection (US vs EU)
- Credential extraction
- URL building
- Authorization header calculation
- Consistent error handling

---

### 3. Error Handling Hierarchy
**Before:**
```typescript
throw new Error(`No application found with name ${appname}`);
```

**After:**
```typescript
class ApplicationNotFoundError extends Error {
  constructor(public appName: string, public attempts: number) {
    super(`Application not found: ${appName} (after ${attempts} attempts)`);
  }
}

// Usage in catch blocks:
catch (error) {
  if (error instanceof ApplicationNotFoundError) {
    core.error(`App "${error.appName}" not found in Veracode`);
  }
}
```

---

### 4. Strategy Pattern for Filters
**Before:**
```typescript
if (pipelineScanFlawFilter.includes('policy')) {
  // ... 20 lines of policy filtering
} else if (pipelineScanFlawFilter.includes('unmitigated')) {
  // ... 20 lines of unmitigated filtering
} else if (pipelineScanFlawFilter.includes('new')) {
  // ... 20 lines of new findings filtering
}
```

**After:**
```typescript
interface FindingFilter {
  filter(findings: Finding[]): Finding[];
  name: string;
}

class PolicyViolationFilter implements FindingFilter {
  filter(findings: Finding[]): Finding[] { /* ... */ }
}

const filter = FilterFactory.create('policy_violations');
const filtered = filter.filter(findings);
```

---

## Refactoring Priorities

### High Priority (Week 1-2)
These create the foundation for everything else:
1. ✓ Create `VeracodeApiClient` class
2. ✓ Create custom error classes
3. ✓ Create test infrastructure (mocks, factories)
4. ✓ Refactor `application-service` to class-based
5. ✓ Refactor `findings-service` to class-based

### Medium Priority (Week 2-3)
Core business logic:
6. ✓ Implement filtering strategies
7. ✓ Refactor `policy-service`
8. ✓ Refactor `pipeline-results-service`
9. ✓ Refactor `policy-results-service`

### Lower Priority (Week 3-4)
Support and integration:
10. ✓ Refactor `check-service`
11. ✓ Create input validators
12. ✓ Create integration tests
13. ✓ Update documentation

---

## File Structure Changes

### New Files to Create
```
src/
├── clients/
│   ├── veracode-api-client.ts         # API abstraction
│   └── github-checks-client.ts        # GitHub abstraction (refactored)
├── errors/
│   ├── veracode-errors.ts             # Custom Veracode errors
│   ├── validation-errors.ts           # Validation errors
│   └── github-errors.ts               # GitHub API errors
├── filters/
│   ├── finding-filter.interface.ts    # Filter contract
│   ├── policy-violation-filter.ts
│   ├── unmitigated-filter.ts
│   ├── new-findings-filter.ts
│   └── filter-factory.ts
├── validators/
│   ├── input-validator.interface.ts
│   ├── pipeline-inputs-validator.ts
│   ├── policy-name-validator.ts
│   └── validator-factory.ts
├── services/                          # Refactored to classes
│   ├── veracode-application.service.ts
│   ├── veracode-findings.service.ts
│   ├── veracode-policy.service.ts
│   ├── pipeline-results.service.ts
│   ├── policy-results.service.ts
│   ├── check-results.service.ts
│   └── action-orchestrator.ts         # Main entrypoint
└── types/
    ├── domain.ts                      # Domain-specific types
    └── config.ts                      # Configuration types

test/
├── unit/
│   ├── clients/
│   │   ├── veracode-api-client.test.ts
│   │   └── github-checks-client.test.ts
│   ├── errors/
│   │   ├── veracode-errors.test.ts
│   │   └── validation-errors.test.ts
│   ├── filters/
│   │   ├── policy-violation-filter.test.ts
│   │   ├── unmitigated-filter.test.ts
│   │   ├── new-findings-filter.test.ts
│   │   └── filter-factory.test.ts
│   ├── validators/
│   │   ├── input-validator.test.ts
│   │   └── validator-factory.test.ts
│   ├── services/
│   │   ├── veracode-application.service.test.ts
│   │   ├── veracode-findings.service.test.ts
│   │   ├── veracode-policy.service.test.ts
│   │   ├── pipeline-results.service.test.ts
│   │   ├── policy-results.service.test.ts
│   │   └── check-results.service.test.ts
│   ├── fixtures/
│   │   ├── veracode-api-responses.ts
│   │   ├── github-api-responses.ts
│   │   ├── input-fixtures.ts
│   │   ├── findings-fixtures.ts
│   │   └── applications-fixtures.ts
│   └── mocks/
│       ├── veracode-api-client.mock.ts
│       ├── github-checks-client.mock.ts
│       ├── fs.mock.ts
│       └── core-mock.ts
└── integration/
    ├── pipeline-to-checks-flow.test.ts
    └── policy-results-flow.test.ts
```

---

## Deleted/Refactored Files

**Files to Refactor (keep same functionality, change implementation):**
- `src/services/application-service.ts` → `src/services/veracode-application.service.ts`
- `src/services/findings-service.ts` → `src/services/veracode-findings.service.ts`
- `src/services/policy-service.ts` → `src/services/veracode-policy.service.ts`
- `src/services/pipeline-results-service.ts` → `src/services/pipeline-results.service.ts`
- `src/services/policy-results-services.ts` → `src/services/policy-results.service.ts`
- `src/services/check-service.ts` → `src/services/check-results.service.ts`

**Files to Refactor (merge/consolidate):**
- `src/api/http-request.ts` + `src/api/veracode-hmac.ts` → `src/clients/veracode-api-client.ts`

**Files to Delete (consolidate into new structure):**
- `src/app-config.ts` → Merge into `src/clients/veracode-api-client.ts`
- `src/checks.ts` → Merge into `src/services/check-results.service.ts`

**Files to Update:**
- `src/main.ts` → Use new `ActionOrchestrator` class
- `src/index.ts` → Keep as-is (entrypoint)
- `src/inputs.ts` → Possibly merge with validators

---

## Testing Infrastructure

### Coverage Configuration
Update `test/unit/jest.config.ts`:
```typescript
export default {
  // ... existing config
  collectCoverageFrom: ['src/**/*.ts', '!src/index.ts'],
  coverageThreshold: {
    global: {
      branches: 100,     // Was 80
      functions: 100,    // Was 80
      lines: 100,        // Was 80
      statements: 100,   // Was 80
    },
  },
  testMatch: [
    '**/test/**/*.test.ts',
    '**/test/**/*.spec.ts',
  ],
};
```

### Test Utilities
Create `test/utils/test-helpers.ts`:
- `asMockedFunction<T>()` - Type-safe mock casting
- `createMockVeracodeApiResponse()` - Response factories
- `createMockGitHubResponse()` - GitHub response factories
- `createMockCoreModule()` - Mock @actions/core
- `waitFor()` - Async test utilities
- `expectToThrowError()` - Error assertion helpers

### Mock Strategy
- **External APIs**: Use jest.mock() with factory functions
- **Files**: Mock fs/promises
- **GitHub**: Mock Octokit
- **Console**: Silence/capture output
- **Core module**: Mock @actions/core fully

---

## Migration Strategy (Zero-Downtime)

### Approach: Incremental Refactoring
1. Keep old procedural code alongside new classes temporarily
2. Create new classes, test thoroughly
3. Update main.ts to use new classes
4. Deprecate old functions
5. Remove old functions once verified

### Example for `application-service.ts`:
```
Phase 1: Create src/services/veracode-application.service.ts (new class)
Phase 2: Keep old src/services/application-service.ts
Phase 3: Update src/main.ts to use new class
Phase 4: Remove old src/services/application-service.ts
Phase 5: Delete old file
```

This ensures we can roll back if needed.

---

## Validation Checkpoints

### After Phase 1 (Days 1-5)
- [ ] VeracodeApiClient has 100% test coverage
- [ ] All custom error classes exist with 100% coverage
- [ ] Mock factories work for all API responses
- [ ] No external API calls in test execution

### After Phase 2 (Days 6-10)
- [ ] 3+ services refactored to classes
- [ ] Each service has 100% coverage
- [ ] No duplication in API calls
- [ ] All dependencies injectable

### After Phase 3 (Days 11-16)
- [ ] All services refactored
- [ ] Filtering strategies implemented
- [ ] Overall coverage > 90%
- [ ] Edge cases tested

### After Phase 4 (Days 17-20)
- [ ] Integration tests pass
- [ ] 100% coverage verified
- [ ] All existing tests pass
- [ ] Documentation updated
- [ ] Performance benchmarks unchanged

---

## Related Documents

- **[OOP_ARCHITECTURE.md](OOP_ARCHITECTURE.md)** - Detailed class designs and interfaces
- **[TESTING_STRATEGY.md](TESTING_STRATEGY.md)** - Testing approach, patterns, and utilities
- **[MIGRATION_GUIDE.md](MIGRATION_GUIDE.md)** - Step-by-step refactoring for each component

---

## Rollback Plan

If issues arise:
1. Keep git commits granular (one change per commit)
2. Each component refactored in separate PR
3. Can revert individual services without affecting others
4. Full rollback: `git revert` to pre-refactoring commit
5. Gradual cutover: Keep old code, add new code, switch via flag

---

## Success Metrics

| Metric | Current | Target | Timeline |
|--------|---------|--------|----------|
| Test Coverage | 5% | 100% | Day 20 |
| Code Duplication | High | Low | Day 15 |
| Cyclomatic Complexity | 8-12 per function | <5 per method | Day 16 |
| Number of Classes | 0 | 15+ | Day 15 |
| Test Count | 1 | 60+ | Day 20 |
| Build Time | 2s | <3s | Day 20 |

