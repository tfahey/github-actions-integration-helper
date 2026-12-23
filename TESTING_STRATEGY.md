# Comprehensive Testing Strategy for 100% Coverage

## Overview

This document outlines a detailed testing strategy to achieve and maintain 100% code coverage across the entire project. The strategy covers unit tests, integration tests, test infrastructure, mocking strategies, and best practices for writing testable code.

**Target Coverage:**
- Statements: 100%
- Branches: 100%
- Functions: 100%
- Lines: 100%

**Expected Test Count:** 135-165 test cases

---

## Testing Architecture

### Test Pyramid

```
                    ▲
                   /│\
                  / │ \  Integration Tests (15-20)
                 /  │  \  - End-to-end workflows
                /   │   \ - Real mocked services
               ┌─────────┐
              /│         │\  Unit Tests (115-145)
             / │         │ \ - Individual functions/methods
            /  │         │  \ - Mocked dependencies
           └───┴─────────┴───┘
                   Test
```

### Test Organization

```
test/
├── unit/                           # Unit tests (95% of tests)
│   ├── clients/
│   │   ├── veracode-api-client.test.ts       (25-30 tests)
│   │   └── github-checks-client.test.ts      (8-10 tests)
│   ├── services/
│   │   ├── veracode-application.service.test.ts   (30-35 tests)
│   │   ├── veracode-findings.service.test.ts      (15-20 tests)
│   │   ├── pipeline-results.service.test.ts       (40-50 tests)
│   │   └── policy-results.service.test.ts         (15-20 tests)
│   ├── errors/
│   │   └── error-classes.test.ts             (10-12 tests)
│   ├── filters/
│   │   └── finding-filters.test.ts           (25-30 tests)
│   ├── validators/
│   │   └── input-validators.test.ts          (20-25 tests)
│   ├── fixtures/
│   │   ├── veracode-responses.ts
│   │   ├── github-responses.ts
│   │   ├── input-fixtures.ts
│   │   └── finding-fixtures.ts
│   └── mocks/
│       ├── veracode-api-client.mock.ts
│       ├── github-checks-client.mock.ts
│       ├── fs.mock.ts
│       └── core-mock.ts
├── integration/                    # Integration tests (5% of tests)
│   ├── pipeline-to-checks.test.ts           (8-10 tests)
│   └── policy-results-flow.test.ts          (5-8 tests)
└── performance/                    # Performance benchmarks (optional)
    └── coverage.test.ts
```

---

## 1. Unit Testing Strategy

### 1.1 Testing Individual Classes

Each class should be tested in isolation with mocked dependencies:

```typescript
// Example: VeracodeApplicationService unit test
describe('VeracodeApplicationService', () => {
  let service: VeracodeApplicationService;
  let mockApiClient: jest.Mocked<VeracodeApiClient>;
  let mockLogger: jest.Mocked<Logger>;

  beforeEach(() => {
    mockApiClient = {
      getApplication: jest.fn(),
      // ... other methods
    };
    mockLogger = {
      info: jest.fn(),
      error: jest.fn(),
      // ...
    };
    service = new VeracodeApplicationService(mockApiClient, mockLogger);
  });

  describe('getApplicationByName', () => {
    it('should return application when found', async () => {
      const mockApp = ApplicationFactory.create({ name: 'MyApp' });
      mockApiClient.getApplication.mockResolvedValue(mockApp);

      const result = await service.getApplicationByName('MyApp');

      expect(result).toEqual(mockApp);
      expect(mockApiClient.getApplication).toHaveBeenCalledWith('MyApp');
    });

    it('should throw ApplicationNotFoundError when application not found', async () => {
      mockApiClient.getApplication.mockRejectedValue(
        new VeracodeApiError(404, 'Not found', '/applications')
      );

      await expect(service.getApplicationByName('NonExistent')).rejects.toThrow(
        ApplicationNotFoundError
      );
    });

    it('should log information about the retrieval', async () => {
      const mockApp = ApplicationFactory.create();
      mockApiClient.getApplication.mockResolvedValue(mockApp);

      await service.getApplicationByName('MyApp');

      expect(mockLogger.info).toHaveBeenCalledWith(
        expect.stringContaining('Retrieving application')
      );
    });
  });

  // ... more test cases
});
```

### 1.2 Test Coverage by Component

#### **API Client (VeracodeApiClient)**

**File:** `test/unit/clients/veracode-api-client.test.ts`

**Test Cases (25-30 total):**

```typescript
describe('VeracodeApiClient', () => {
  describe('initialization', () => {
    it('should detect US region from standard API ID')
    it('should detect EU region from EU-prefixed API ID')
    it('should extract credentials correctly from EU format')
    it('should throw on invalid credentials format') // Negative case
  });

  describe('getApplication', () => {
    it('should construct correct URL and headers')
    it('should return parsed application data')
    it('should handle empty response')
    it('should handle 404 error')
    it('should retry on network timeout') // If implemented
    it('should throw on JSON parse error')
  });

  describe('getFindings', () => {
    it('should request with correct pagination parameters')
    it('should handle findings array response')
    it('should handle empty findings list')
    it('should handle API error response')
  });

  describe('deleteSandbox', () => {
    it('should construct DELETE request correctly')
    it('should handle success response')
    it('should handle 403 Forbidden error')
    it('should handle 404 Not Found error')
  });

  describe('registerBuild', () => {
    it('should serialize build payload correctly')
    it('should include auth headers')
    it('should handle successful registration')
    it('should handle validation error response')
  });

  describe('error handling', () => {
    it('should wrap network errors')
    it('should preserve HTTP status codes')
    it('should include endpoint in error context')
  });
});
```

#### **Services (Application, Findings, etc.)**

Each service should have similar comprehensive coverage:

```typescript
describe('VeracodeApplicationService', () => {
  describe('getApplicationByName', () => {
    // 5-6 test cases: happy path, not found, error handling, logging
  });

  describe('validateApplicationExists', () => {
    // 3-4 test cases: exists, doesn't exist, error propagation
  });

  describe('getPolicyName', () => {
    // 4-5 test cases: has policy, no policies, error handling
  });

  describe('removeSandbox', () => {
    // 4-5 test cases: success, not found, error handling
  });

  describe('trimSandboxes', () => {
    // 5-6 test cases: trim from 10 to 5, no-op if already under, error cases
  });
});
```

#### **Filtering Strategies**

```typescript
describe('Finding Filters', () => {
  describe('PolicyViolationFilter', () => {
    it('should filter to only policy violations')
    it('should return empty array when no violations')
    it('should handle malformed finding objects')
  });

  describe('UnmitigatedFilter', () => {
    it('should filter to unmitigated findings')
    it('should handle missing mitigated_findings list')
    it('should return all when none are mitigated')
  });

  describe('NewFindingsFilter', () => {
    it('should filter to only new findings')
    it('should return empty when no new findings')
  });

  describe('FilterFactory', () => {
    it('should create correct filter for each type')
    it('should throw for invalid filter type')
    it('should list all available filters')
  });
});
```

---

## 2. Mocking Strategy

### 2.1 Mock Factories

Create reusable mock factories for consistent test data:

```typescript
// test/unit/mocks/veracode-api-client.mock.ts
export class MockVeracodeApiClient {
  getApplication = jest.fn();
  getFindings = jest.fn();
  deleteSandbox = jest.fn();
  registerBuild = jest.fn();
  // ... other methods

  static create(overrides?: Partial<VeracodeApiClient>): jest.Mocked<VeracodeApiClient> {
    return {
      getApplication: jest.fn(),
      getFindings: jest.fn(),
      deleteSandbox: jest.fn(),
      registerBuild: jest.fn(),
      ...overrides,
    } as jest.Mocked<VeracodeApiClient>;
  }
}

// Usage in tests
const mockApiClient = MockVeracodeApiClient.create();
mockApiClient.getApplication.mockResolvedValue(ApplicationFactory.create());
```

### 2.2 Test Data Factories

```typescript
// test/unit/fixtures/application-factory.ts
export class ApplicationFactory {
  static create(overrides?: Partial<Application>): Application {
    return {
      id: 'app-123',
      guid: 'guid-456',
      name: 'Test Application',
      profile: {
        name: 'Test Profile',
        policies: [
          {
            id: 'policy-789',
            name: 'High Policy',
          },
        ],
      },
      ...overrides,
    };
  }

  static createList(count: number): Application[] {
    return Array.from({ length: count }, (_, i) =>
      this.create({ id: `app-${i}`, name: `App ${i}` })
    );
  }
}

// Usage
const app = ApplicationFactory.create({ name: 'MyApp' });
const apps = ApplicationFactory.createList(5);
```

### 2.3 GitHub API Mocking

```typescript
// test/unit/mocks/github-checks-client.mock.ts
export const mockOctokitInstance = {
  checks: {
    create: jest.fn().mockResolvedValue({ data: { id: 1 } }),
    update: jest.fn().mockResolvedValue({ data: {} }),
  },
  repos: {
    get: jest.fn().mockResolvedValue({
      data: { visibility: 'public' },
    }),
  },
};

jest.mock('@octokit/rest', () => ({
  Octokit: jest.fn(() => mockOctokitInstance),
}));
```

### 2.4 File System Mocking

```typescript
// test/unit/mocks/fs.mock.ts
jest.mock('fs/promises', () => ({
  readFile: jest.fn(),
  writeFile: jest.fn(),
  unlink: jest.fn(),
}));

export const mockReadFile = readFile as jest.MockedFunction<typeof readFile>;

// Usage in tests
mockReadFile.mockResolvedValue(JSON.stringify(scanResults));
```

---

## 3. Integration Testing Strategy

### 3.1 End-to-End Pipeline Test

```typescript
// test/integration/pipeline-to-checks.test.ts
describe('Pipeline Results to GitHub Checks Integration', () => {
  let orchestrator: ActionOrchestrator;
  let mockApiClient: jest.Mocked<VeracodeApiClient>;
  let mockChecksClient: jest.Mocked<GithubChecksClient>;

  beforeEach(() => {
    mockApiClient = MockVeracodeApiClient.create();
    mockChecksClient = MockGithubChecksClient.create();
    // ... setup
  });

  it('should process pipeline results end-to-end', async () => {
    // Setup: Mock API responses
    const mockApp = ApplicationFactory.create();
    const mockFindings = FindingFactory.createList(5);
    const mockMitigated = FindingFactory.createList(2);

    mockApiClient.getApplication.mockResolvedValue(mockApp);
    mockApiClient.getFindings.mockResolvedValue(mockFindings);

    // Execute
    const result = await orchestrator.preparePipelineResults({
      appId: 'app-123',
      resultsFile: './results.json',
      filterType: 'policy_violations',
    });

    // Verify: Check that GitHub API was called correctly
    expect(mockChecksClient.updateCheckRun).toHaveBeenCalledWith(
      expect.objectContaining({
        status: 'completed',
        output: expect.objectContaining({
          annotations: expect.any(Array),
        }),
      })
    );

    // Verify: Check result details
    expect(result.findingsCount).toBe(5);
    expect(result.finalCount).toBe(3); // After filtering
  });

  it('should handle errors gracefully in pipeline', async () => {
    mockApiClient.getApplication.mockRejectedValue(
      new ApplicationNotFoundError('NonExistent')
    );

    await expect(() =>
      orchestrator.preparePipelineResults({
        appId: 'unknown',
        resultsFile: './results.json',
      })
    ).rejects.toThrow(ApplicationNotFoundError);
  });
});
```

---

## 4. Test Utilities and Helpers

### 4.1 Assertion Helpers

```typescript
// test/utils/test-helpers.ts

/**
 * Type-safe mock function casting
 */
export function asMockedFunction<T extends (...args: any[]) => any>(fn: T) {
  return fn as jest.Mocked<T>;
}

/**
 * Assert error message contains expected text
 */
export function expectErrorMessage(error: Error, expectedText: string) {
  expect(error.message).toContain(expectedText);
}

/**
 * Assert error is of specific type
 */
export function expectErrorType<T extends Error>(
  error: unknown,
  errorType: new (...args: any[]) => T
): asserts error is T {
  expect(error).toBeInstanceOf(errorType);
}

/**
 * Wait for async operation with timeout
 */
export async function waitFor(
  callback: () => Promise<void> | void,
  timeout = 1000,
  interval = 50
) {
  const start = Date.now();
  let lastError;

  while (Date.now() - start < timeout) {
    try {
      await callback();
      return;
    } catch (error) {
      lastError = error;
      await new Promise(resolve => setTimeout(resolve, interval));
    }
  }

  throw new Error(
    `Timeout waiting for condition. Last error: ${lastError}`
  );
}

/**
 * Create spy for console methods
 */
export function spyOnConsole() {
  return {
    log: jest.spyOn(console, 'log').mockImplementation(),
    error: jest.spyOn(console, 'error').mockImplementation(),
    warn: jest.spyOn(console, 'warn').mockImplementation(),
  };
}
```

### 4.2 Setup and Teardown

```typescript
// test/utils/setup.ts
export function setupTestEnvironment() {
  beforeAll(() => {
    // Set up test environment
    process.env.NODE_ENV = 'test';
  });

  afterEach(() => {
    // Reset all mocks between tests
    jest.clearAllMocks();
  });

  afterAll(() => {
    // Clean up after all tests
    jest.restoreAllMocks();
  });
}

// Usage in test files
describe('MyService', () => {
  setupTestEnvironment();

  // ... tests
});
```

---

## 5. Edge Cases and Error Scenarios

### 5.1 Testing Error Paths

```typescript
describe('Error Handling', () => {
  it('should handle API timeout gracefully', async () => {
    mockApiClient.getApplication.mockRejectedValue(
      new Error('Request timeout')
    );

    await expect(service.getApplicationByName('app')).rejects.toThrow();
  });

  it('should handle malformed JSON response', async () => {
    mockReadFile.mockResolvedValue('{ invalid json }');

    await expect(service.loadResults()).rejects.toThrow(
      'Invalid JSON in results file'
    );
  });

  it('should handle missing required fields', async () => {
    const incompleteApp = ApplicationFactory.create({
      profile: { policies: [] }, // No policies
    });
    mockApiClient.getApplication.mockResolvedValue(incompleteApp);

    await expect(service.getPolicyName('app')).rejects.toThrow(
      NoPoliciesFoundError
    );
  });

  it('should handle null/undefined values', async () => {
    const app = ApplicationFactory.create({ profile: null as any });
    mockApiClient.getApplication.mockResolvedValue(app);

    await expect(service.getPolicyName('app')).rejects.toThrow();
  });
});
```

### 5.2 Boundary Condition Tests

```typescript
describe('Boundary Conditions', () => {
  it('should handle zero findings', async () => {
    const result = await service.filterFindings([]);
    expect(result).toEqual([]);
  });

  it('should handle maximum findings (1000+)', async () => {
    const findings = FindingFactory.createList(1500);
    const result = await service.filterFindings(findings);
    expect(result).toHaveLength(1000); // API limit
  });

  it('should handle very long strings', async () => {
    const longName = 'a'.repeat(5000);
    const result = await service.validateApplicationName(longName);
    expect(result).toBe(false); // Validation should fail
  });

  it('should handle special characters in paths', async () => {
    const specialPath = '/path/with/$pecial/ch@rs/file.txt';
    const annotation = AnnotationBuilder.create({
      path: specialPath,
    });
    expect(annotation.path).toBe(specialPath);
  });
});
```

---

## 6. Coverage Reporting

### 6.1 Jest Configuration Update

```typescript
// test/unit/jest.config.ts
export default {
  rootDir: '../../',
  preset: 'ts-jest',
  testEnvironment: 'jest-environment-node',
  transform: {
    '^.+\\.tsx?$': ['ts-jest', { tsconfig: '<rootDir>/tsconfig.json' }],
  },
  
  // Coverage configuration
  collectCoverageFrom: [
    'src/**/*.ts',
    '!src/index.ts',
    '!src/**/*.d.ts',
  ],
  
  // STRICT: 100% coverage required
  coverageThreshold: {
    global: {
      branches: 100,
      functions: 100,
      lines: 100,
      statements: 100,
    },
  },
  
  // Coverage reporting formats
  coverageReporters: [
    'text-summary',
    'text',
    'html',
    'lcov',
    'json',
  ],
  
  // Test patterns
  testMatch: [
    '**/test/**/*.test.ts',
    '**/test/**/*.spec.ts',
  ],
};
```

### 6.2 Coverage Verification Script

```bash
#!/bin/bash
# scripts/verify-coverage.sh

set -e

echo "Running tests with coverage..."
npm run test:coverage

# Parse coverage report
COVERAGE=$(cat coverage/coverage-summary.json | jq '.total.lines.pct')

echo ""
echo "Coverage Report:"
echo "  Lines: $COVERAGE%"

if (( $(echo "$COVERAGE < 100" | bc -l) )); then
  echo "❌ Coverage below 100%!"
  exit 1
else
  echo "✅ 100% coverage achieved!"
  exit 0
fi
```

---

## 7. Test Maintenance and Evolution

### 7.1 Keeping Tests in Sync

**When refactoring code:**
1. Update affected test files alongside code changes
2. Run tests after every change: `npm run test:unit`
3. Check coverage hasn't decreased: `npm run test:coverage`
4. Update snapshots only when behavior intentionally changes

**When adding features:**
1. Write tests first (TDD approach recommended)
2. Implement feature to pass tests
3. Refactor without breaking tests
4. Verify coverage doesn't decrease

### 7.2 Test Review Checklist

Before merging a PR with tests:
- [ ] All tests pass: `npm run test:unit`
- [ ] Coverage is 100%: `npm run test:coverage`
- [ ] No skipped tests (`.skip`, `.only`)
- [ ] No hardcoded timeouts
- [ ] Tests are isolated (no interdependencies)
- [ ] Mock cleanup in `afterEach`
- [ ] Descriptive test names
- [ ] Comments explain "why", not "what"

---

## 8. Running Tests

### Common Commands

```bash
# Run all unit tests
npm run test:unit

# Run tests in watch mode (for development)
npm run test:unit -- --watch

# Run specific test file
npm run test:unit -- services/application.service.test.ts

# Run tests matching pattern
npm run test:unit -- --testNamePattern="getApplicationByName"

# Generate coverage report
npm run test:coverage

# Update snapshots (if using snapshot testing)
npm run test:unit -- -u

# Run tests in CI mode (no watch)
npm run test:unit -- --ci --coverage
```

### CI Integration

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run test:coverage
      - uses: codecov/codecov-action@v2
        with:
          files: ./coverage/lcov.info
```

---

## 9. Best Practices

### 9.1 Writing Effective Tests

✅ **DO:**
- Test one thing per test
- Use descriptive names: `should_return_error_when_application_not_found`
- Arrange-Act-Assert pattern: Setup → Execute → Verify
- Test public API, not implementation details
- Mock external dependencies
- Create helper factories for test data

❌ **DON'T:**
- Test implementation details
- Create interdependent tests
- Use hardcoded sleep/timeout
- Share state between tests
- Test third-party libraries
- Write overly complex assertions

### 9.2 Test Organization

```typescript
// Good: Organized with nested describes
describe('VeracodeApplicationService', () => {
  describe('getApplicationByName', () => {
    describe('when application exists', () => {
      it('should return the application')
      it('should log the retrieval')
    })
    describe('when application does not exist', () => {
      it('should throw ApplicationNotFoundError')
      it('should log a warning')
    })
  })
})

// Bad: Flat, unclear structure
describe('VeracodeApplicationService', () => {
  it('test 1')
  it('test 2')
  it('test 3')
  // ... unclear what's being tested
})
```

