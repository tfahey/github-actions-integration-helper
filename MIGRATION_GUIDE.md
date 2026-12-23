# Step-by-Step Migration Guide

## Overview

This guide provides detailed, step-by-step instructions for refactoring each component from procedural to object-oriented design. Each section can be completed independently but should follow the prioritization order outlined in the REFACTORING_PLAN.md.

**Key Principle:** Each refactoring maintains existing functionality while improving testability and code organization.

---

## Phase 1: Foundation (Days 1-5)

### Step 1.1: Create VeracodeApiClient Class

**Files to Create:**
- `src/clients/veracode-api-client.ts`
- `test/unit/clients/veracode-api-client.test.ts`

**Current Code to Extract From:**
- `src/api/http-request.ts` (all 3 functions)
- `src/api/veracode-hmac.ts`

**Detailed Instructions:**

#### 1.1.1 Create the class structure

```typescript
// src/clients/veracode-api-client.ts

import * as core from '@actions/core';
import { calculateAuthorizationHeader } from '../api/veracode-hmac';
import appConfig from '../app-config';

interface ApiResource {
  uri: string;
  method: 'GET' | 'POST' | 'DELETE';
  query?: Record<string, string | number | boolean>;
  body?: any;
}

interface ApiResponse<T> {
  status: number;
  data: T;
}

export class VeracodeApiClient {
  private region: 'US' | 'EU';
  private hostName: string;
  private apiId: string;
  private apiKey: string;

  constructor(vid: string, vkey: string) {
    this.region = this.detectRegion(vid);
    const { id, key } = this.extractCredentials(vid, vkey);
    this.apiId = id;
    this.apiKey = key;
    this.hostName = this.getHostName();
  }

  async get<T>(resource: ApiResource): Promise<T> {
    const response = await this.request<T>('GET', resource);
    return response.data;
  }

  async post<T>(resource: ApiResource): Promise<T> {
    const response = await this.request<T>('POST', resource);
    return response.data;
  }

  async delete(resource: ApiResource): Promise<void> {
    await this.request<void>('DELETE', resource);
  }

  private async request<T>(method: string, resource: ApiResource): Promise<ApiResponse<T>> {
    const url = this.buildUrl(resource.uri, resource.query);
    const headers = this.buildHeaders(method, resource.uri);

    core.debug(`${method} ${url}`);

    try {
      const response = await fetch(url, {
        method,
        headers,
        body: resource.body ? JSON.stringify(resource.body) : undefined,
      });

      if (!response.ok) {
        const errorText = await response.text();
        throw new Error(`API Error (${response.status}): ${errorText}`);
      }

      const data = await response.json();
      return { status: response.status, data };
    } catch (error) {
      core.error(`Failed to call ${method} ${url}: ${error}`);
      throw error;
    }
  }

  private buildUrl(uri: string, query?: Record<string, any>): string {
    const url = new URL(`https://${this.hostName}${uri}`);
    if (query) {
      Object.entries(query).forEach(([key, value]) => {
        if (value !== undefined && value !== null) {
          url.searchParams.append(key, String(value));
        }
      });
    }
    return url.toString();
  }

  private buildHeaders(method: string, uri: string): Record<string, string> {
    const authHeader = calculateAuthorizationHeader({
      id: this.apiId,
      key: this.apiKey,
      host: this.hostName,
      url: uri,
      method,
    });

    return {
      Authorization: authHeader,
      'Content-Type': 'application/json',
    };
  }

  private detectRegion(vid: string): 'US' | 'EU' {
    return vid.startsWith('vera01ei-') ? 'EU' : 'US';
  }

  private extractCredentials(vid: string, vkey: string): { id: string; key: string } {
    const id = vid.includes('-') ? vid.split('-')[1] : vid;
    const key = vkey.includes('-') ? vkey.split('-')[1] : vkey;
    return { id, key };
  }

  private getHostName(): string {
    return this.region === 'EU'
      ? appConfig.hostName.veracode.eu
      : appConfig.hostName.veracode.us;
  }
}
```

#### 1.1.2 Identify all current usages

```bash
# Find all calls to http-request functions
grep -r "http\.getResourceByAttribute" src/
grep -r "http\.deleteResourceById" src/
grep -r "http\.postResourceByAttribute" src/
```

**Current usages:**
- `application-service.ts` - 1 call to `getResourceByAttribute`
- `findings-service.ts` - 1 call to `getResourceByAttribute`
- `application-service.ts` - 1 call to `deleteResourceById`
- `application-service.ts` - 1 call to `postResourceByAttribute`

#### 1.1.3 Create comprehensive tests (25-30 tests)

```typescript
// test/unit/clients/veracode-api-client.test.ts

import { VeracodeApiClient } from '../../../src/clients/veracode-api-client';

describe('VeracodeApiClient', () => {
  let client: VeracodeApiClient;

  describe('initialization', () => {
    it('should detect US region from standard API ID', () => {
      client = new VeracodeApiClient('standard-id', 'key');
      expect(client['region']).toBe('US');
    });

    it('should detect EU region from EU-prefixed API ID', () => {
      client = new VeracodeApiClient('vera01ei-eu-id', 'vera01ei-eu-key');
      expect(client['region']).toBe('EU');
    });

    it('should extract credentials from EU format', () => {
      client = new VeracodeApiClient('vera01ei-extracted-id', 'vera01ei-extracted-key');
      expect(client['apiId']).toBe('extracted-id');
      expect(client['apiKey']).toBe('extracted-key');
    });

    // ... more initialization tests
  });

  describe('get', () => {
    beforeEach(() => {
      client = new VeracodeApiClient('test-id', 'test-key');
      global.fetch = jest.fn();
    });

    it('should make GET request with correct URL', async () => {
      (global.fetch as jest.Mock).mockResolvedValue({
        ok: true,
        json: async () => ({ data: 'value' }),
      });

      await client.get({ uri: '/applications', method: 'GET' });

      expect(global.fetch).toHaveBeenCalledWith(
        expect.stringContaining('/applications'),
        expect.objectContaining({ method: 'GET' })
      );
    });

    // ... more get tests
  });

  // ... post, delete, error handling tests
});
```

#### 1.1.4 Update affected services

After tests pass, update services to use the new client:

```typescript
// src/services/application-service.ts (before)
const applicationResponse = await http.getResourceByAttribute<VeracodeApplication.ResultsData>(
  vid,
  vkey,
  getApplicationByNameResource
);

// After
const applicationResponse = await apiClient.get<VeracodeApplication.ResultsData>({
  uri: '/appsec/v2/applications',
  method: 'GET',
  query: { name: encodeURIComponent(appname) },
});
```

#### 1.1.5 Verification Checklist

- [ ] New `VeracodeApiClient` class created
- [ ] All 25-30 tests pass
- [ ] 100% coverage on the client class
- [ ] Old `http-request.ts` functions no longer used
- [ ] All services updated to use new client
- [ ] All existing tests still pass
- [ ] No console warnings about unused functions

---

### Step 1.2: Create Custom Error Classes

**Files to Create:**
- `src/errors/veracode-errors.ts`
- `src/errors/github-errors.ts`
- `test/unit/errors/error-classes.test.ts`

**Instructions:**

```typescript
// src/errors/veracode-errors.ts

export class VeracodeError extends Error {
  constructor(message: string, public readonly cause?: Error) {
    super(message);
    Object.setPrototypeOf(this, VeracodeError.prototype);
  }
}

export class VeracodeApiError extends VeracodeError {
  constructor(
    public readonly statusCode: number,
    message: string,
    public readonly endpoint: string,
    cause?: Error
  ) {
    super(`Veracode API Error (${statusCode}): ${message}`, cause);
    Object.setPrototypeOf(this, VeracodeApiError.prototype);
  }
}

export class ApplicationNotFoundError extends VeracodeError {
  constructor(public readonly appName: string) {
    super(`Application not found: ${appName}`);
    Object.setPrototypeOf(this, ApplicationNotFoundError.prototype);
  }
}

export class NoPoliciesFoundError extends VeracodeError {
  constructor(public readonly appName: string) {
    super(`No policies configured for application: ${appName}`);
    Object.setPrototypeOf(this, NoPoliciesFoundError.prototype);
  }
}
```

**Tests:**
```typescript
describe('Error Classes', () => {
  it('should create ApplicationNotFoundError with app name', () => {
    const error = new ApplicationNotFoundError('MyApp');
    expect(error.appName).toBe('MyApp');
    expect(error.message).toContain('MyApp');
  });

  it('should preserve cause chain', () => {
    const cause = new Error('Network timeout');
    const error = new VeracodeApiError(500, 'Server error', '/endpoint', cause);
    expect(error.cause).toBe(cause);
  });

  // ... more error tests
});
```

**Update Services:**
Replace all `throw new Error(...)` with appropriate custom errors.

---

### Step 1.3: Create Test Infrastructure & Mocks

**Files to Create:**
- `test/unit/mocks/veracode-api-client.mock.ts`
- `test/unit/mocks/github-checks-client.mock.ts`
- `test/utils/test-helpers.ts`
- `test/unit/fixtures/finding-factory.ts`
- `test/unit/fixtures/application-factory.ts`

**Example Factory:**

```typescript
// test/unit/fixtures/application-factory.ts
import { Application } from '../../../src/namespaces/VeracodeApplication';

export class ApplicationFactory {
  static create(overrides?: Partial<Application>): Application {
    return {
      id: 'app-123',
      guid: 'guid-456',
      name: 'Test App',
      profile: {
        name: 'Test Profile',
        policies: [{ id: 'policy-1', name: 'Default' }],
      },
      ...overrides,
    };
  }

  static createList(count: number, overrides?: Partial<Application>): Application[] {
    return Array.from({ length: count }, (_, i) =>
      this.create({ id: `app-${i}`, name: `App ${i}`, ...overrides })
    );
  }
}
```

**Verification Checklist:**
- [ ] Error classes created with 100% coverage
- [ ] Mock factories created and tested
- [ ] Test helpers implemented
- [ ] No existing tests broken

---

## Phase 2: Core Services (Days 6-10)

### Step 2.1: Refactor ApplicationService to Class

**Current File:** `src/services/application-service.ts` (493 lines)  
**New File:** `src/services/veracode-application.service.ts`

**Migration Process:**

#### 2.1.1 Create the class

```typescript
// src/services/veracode-application.service.ts

import * as core from '@actions/core';
import { VeracodeApiClient } from '../clients/veracode-api-client';
import { Application } from '../namespaces/VeracodeApplication';
import { ApplicationNotFoundError } from '../errors/veracode-errors';

export class VeracodeApplicationService {
  constructor(
    private apiClient: VeracodeApiClient,
    private logger = core,
  ) {}

  async getApplicationByName(name: string): Promise<Application> {
    this.logger.info(`Retrieving application: ${name}`);

    try {
      const response = await this.apiClient.get<any>({
        uri: '/appsec/v2/applications',
        method: 'GET',
        query: { name: encodeURIComponent(name) },
      });

      const apps = response._embedded?.applications || [];
      if (apps.length === 0) {
        throw new ApplicationNotFoundError(name);
      }

      const exact = apps.find(a => a.profile?.name === name);
      if (!exact) {
        this.logger.warning(`Using first match for application name: ${name}`);
        return apps[0];
      }

      this.logger.info(`Application found: ${exact.id}`);
      return exact;
    } catch (error) {
      if (error instanceof ApplicationNotFoundError) throw error;
      this.logger.error(`Failed to get application: ${error}`);
      throw error;
    }
  }

  async validateApplicationExists(name: string): Promise<boolean> {
    try {
      await this.getApplicationByName(name);
      return true;
    } catch (error) {
      if (error instanceof ApplicationNotFoundError) return false;
      throw error;
    }
  }

  async getPolicyName(applicationName: string): Promise<string> {
    const app = await this.getApplicationByName(applicationName);
    if (!app.profile?.policies?.length) {
      throw new Error(`No policies found for application: ${applicationName}`);
    }
    return app.profile.policies[0].name;
  }

  async removeSandbox(sandboxId: string): Promise<void> {
    this.logger.info(`Removing sandbox: ${sandboxId}`);
    await this.apiClient.delete({
      uri: `/appsec/v1/sandboxes/${sandboxId}`,
      method: 'DELETE',
    });
    this.logger.info(`Sandbox removed successfully`);
  }

  // ... other methods
}
```

#### 2.1.2 Write comprehensive tests (30-35 tests)

```typescript
// test/unit/services/veracode-application.service.test.ts

describe('VeracodeApplicationService', () => {
  let service: VeracodeApplicationService;
  let mockApiClient: jest.Mocked<VeracodeApiClient>;
  let mockLogger: any;

  beforeEach(() => {
    mockApiClient = {
      get: jest.fn(),
      post: jest.fn(),
      delete: jest.fn(),
    } as any;

    mockLogger = {
      info: jest.fn(),
      warning: jest.fn(),
      error: jest.fn(),
    };

    service = new VeracodeApplicationService(mockApiClient, mockLogger);
  });

  describe('getApplicationByName', () => {
    it('should return application when found', async () => {
      const app = ApplicationFactory.create({ name: 'MyApp' });
      mockApiClient.get.mockResolvedValue({
        _embedded: { applications: [app] },
      });

      const result = await service.getApplicationByName('MyApp');

      expect(result).toEqual(app);
    });

    it('should throw when application not found', async () => {
      mockApiClient.get.mockResolvedValue({
        _embedded: { applications: [] },
      });

      await expect(service.getApplicationByName('Unknown')).rejects.toThrow(
        ApplicationNotFoundError
      );
    });

    // ... more test cases
  });

  // ... more test suites
});
```

#### 2.1.3 Update main.ts to use new class

```typescript
// src/main.ts (updated)
import { VeracodeApplicationService } from './services/veracode-application.service';

export async function run(): Promise<void> {
  const inputs = parseInputs(core.getInput);
  const apiClient = new VeracodeApiClient(inputs.vid, inputs.vkey);
  const applicationService = new VeracodeApplicationService(apiClient);

  switch (inputs.action) {
    case 'validatePolicyName':
      await applicationService.validatePolicyName(inputs);
      break;
    // ... other cases
  }
}
```

**Verification Checklist:**
- [ ] New service class created
- [ ] 30-35 tests pass with 100% coverage
- [ ] Old function-based code removed or deprecated
- [ ] main.ts uses new class
- [ ] All existing functionality preserved

---

### Step 2.2: Refactor FindingsService

Follow the same pattern as ApplicationService. This is typically smaller and faster.

**Expected:**
- 15-20 tests
- Removes 60+ lines of code duplication
- Improves error handling

---

### Step 2.3: Refactor PolicyService

Simple service with just one main function.

**Expected:**
- 8-10 tests
- Minimal refactoring needed
- Focus on dependency injection

---

## Phase 3: Complex Services & Strategies (Days 11-16)

### Step 3.1: Extract Filtering Strategy Pattern

**Current Location:** 150+ lines in `pipeline-results-service.ts`

**New Files:**
- `src/filters/finding-filter.interface.ts`
- `src/filters/policy-violation-filter.ts`
- `src/filters/unmitigated-filter.ts`
- `src/filters/new-findings-filter.ts`
- `src/filters/filter-factory.ts`
- `test/unit/filters/finding-filters.test.ts`

**Instructions:**

```typescript
// src/filters/finding-filter.interface.ts
export interface FindingFilter {
  filter(findings: Finding[]): Finding[];
  readonly name: string;
  readonly description: string;
}

// src/filters/policy-violation-filter.ts
export class PolicyViolationFilter implements FindingFilter {
  name = 'policy_violations';
  description = 'Only findings that violate the security policy';

  filter(findings: Finding[]): Finding[] {
    return findings.filter(f => f.violates_policy === true);
  }
}

// Similar for Unmitigated, NewFindings, etc.

// src/filters/filter-factory.ts
export class FilterFactory {
  private static filters: Map<string, FindingFilter> = new Map([
    ['policy_violations', new PolicyViolationFilter()],
    ['unmitigated_results', new UnmitigatedFilter()],
    ['new_findings', new NewFindingsFilter()],
    // ... etc
  ]);

  static create(filterType: string): FindingFilter {
    const filter = this.filters.get(filterType);
    if (!filter) {
      throw new Error(`Unknown filter type: ${filterType}`);
    }
    return filter;
  }
}
```

**Update pipeline-results-service:**

```typescript
// Before: 150+ lines of if/else logic
if (pipelineScanFlawFilter.includes('policy')) {
  filteredFindings = findingsArray;
} else if (pipelineScanFlawFilter.includes('unmitigated')) {
  // ... different logic
}

// After: Clean one-liner
const filter = FilterFactory.create(inputs.pipelineScanFlawFilter);
const finalFindings = filter.filter(findingsArray);
```

**Tests:**
- 25-30 tests covering all filter types
- Edge cases: empty arrays, null values, malformed findings

---

### Step 3.2: Refactor PipelineResultsService

Largest service, complex logic.

**Expected:**
- 40-50 tests
- Significant reduction in complexity
- Use of injected dependencies
- Clear separation of concerns

---

### Step 3.3: Refactor PolicyResultsService

Similar to PipelineResultsService.

**Expected:**
- 15-20 tests
- Less complex than pipeline service
- Reuse filter strategies

---

## Phase 4: Integration & Validation (Days 17-20)

### Step 4.1: Create InputValidators

**Files:**
- `src/validators/input-validator.interface.ts`
- `src/validators/pipeline-results-validator.ts`
- `src/validators/policy-results-validator.ts`
- `test/unit/validators/input-validators.test.ts`

**Example:**

```typescript
// src/validators/input-validator.interface.ts
export interface InputValidator {
  validate(inputs: Inputs): ValidationResult;
}

export interface ValidationResult {
  isValid: boolean;
  errors: ValidationError[];
}

// src/validators/pipeline-results-validator.ts
export class PipelineResultsValidator implements InputValidator {
  validate(inputs: Inputs): ValidationResult {
    const errors: ValidationError[] = [];

    if (!inputs.token) {
      errors.push({ field: 'token', message: 'GitHub token is required' });
    }
    if (!inputs.checkRunId) {
      errors.push({ field: 'checkRunId', message: 'Check run ID is required' });
    }
    // ... more validations

    return {
      isValid: errors.length === 0,
      errors,
    };
  }
}
```

**Tests:** 20-25 tests covering all validation scenarios

---

### Step 4.2: Create Integration Tests

```typescript
// test/integration/pipeline-to-checks.test.ts

describe('Pipeline Results to GitHub Checks Integration', () => {
  it('should process end-to-end: scan → filter → annotate → check', async () => {
    // Setup mocks
    const mockApp = ApplicationFactory.create();
    const mockFindings = FindingFactory.createList(5);

    // Execute
    const result = await pipelineService.preparePipelineResults(inputs);

    // Verify
    expect(mockChecksClient.updateCheckRun).toHaveBeenCalled();
    expect(result.finalCount).toBeGreaterThan(0);
  });
});
```

**Expected:** 15-20 integration tests

---

### Step 4.3: Final Coverage Audit

```bash
# Generate full coverage report
npm run test:coverage

# Check if 100%
npm run test:coverage | grep "100" | wc -l

# If less than 100%, identify gaps
npm run test:coverage -- --verbose
```

**Verification:**
- [ ] All sources files have 100% coverage
- [ ] All branches covered
- [ ] All error paths tested
- [ ] No skipped tests
- [ ] No hardcoded timeouts

---

## Troubleshooting

### Issue: Mock not working as expected

**Solution:**
```typescript
// Use beforeEach to reset mocks
beforeEach(() => {
  jest.clearAllMocks();
});

// Make sure to properly type mocks
const mockClient = mockApiClient as jest.Mocked<VeracodeApiClient>;
```

### Issue: Circular dependencies after refactoring

**Solution:**
- Move shared types to `src/types/`
- Use interfaces instead of concrete classes in parameters
- Review import chains with `npx depcruise`

### Issue: Existing code breaks after refactoring

**Solution:**
- Keep old functions temporarily (mark as deprecated)
- Update callers gradually
- Run full test suite after each change
- Commit frequently with git for easy rollback

---

## Next Steps After Refactoring

1. **Update Documentation**
   - Add architecture diagrams
   - Update API documentation
   - Add development guide

2. **Performance Testing**
   - Benchmark refactored code vs original
   - Ensure no performance regressions

3. **Code Review**
   - Have team review architecture
   - Document decisions for future maintainers

4. **Monitor in Production**
   - Deploy refactored code
   - Monitor for any issues
   - Gather feedback

