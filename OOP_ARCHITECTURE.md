# Object-Oriented Architecture Design

## Overview

This document describes the new class-based architecture with detailed designs for each major component. The refactoring moves from procedural, function-based services to a fully object-oriented design with clear separation of concerns, dependency injection, and testability.

---

## Core Principles

1. **Single Responsibility Principle** - Each class has one reason to change
2. **Open/Closed Principle** - Open for extension (via interfaces), closed for modification
3. **Liskov Substitution** - Classes implementing interfaces are interchangeable
4. **Interface Segregation** - Interfaces are focused and minimal
5. **Dependency Inversion** - Depend on abstractions, not concrete implementations

---

## Layer Architecture

```
┌─────────────────────────────────────────┐
│        Action Orchestrator              │  Coordinates the workflow
│    (src/services/action-orchestrator)   │
└────────────┬────────────────────────────┘
             │
      ┌──────┴──────────────────────────────────────┐
      │                                              │
┌─────▼──────────────┐                   ┌──────────▼──────────┐
│  Business Services │                   │  Validation Layer   │
│  - Application     │                   │  - InputValidator   │
│  - Findings        │                   │  - PolicyValidator  │
│  - Pipeline Res.   │                   │  - Strategies       │
│  - Policy Res.     │                   └─────────────────────┘
│  - Check Results   │
└─────────┬──────────┘
          │
    ┌─────┴─────────────────────┬──────────────────────┐
    │                           │                      │
┌───▼──────────┐    ┌──────────▼──────┐  ┌───────────▼────────┐
│ VeracodeAPI  │    │ GithubChecks    │  │ Filtering          │
│ Client       │    │ Client          │  │ Strategies         │
└───┬──────────┘    └────────┬────────┘  │ - PolicyViolation  │
    │                        │            │ - Unmitigated      │
    │                        │            │ - NewFindings      │
    │        ┌───────────────┼────────────┤ - etc.             │
    │        │               │            └────────────────────┘
┌───▼────────▼───┐  ┌────────▼────────┐
│  Error Classes │  │  Config & Types │
│  - Veracode    │  │  - Domain Types │
│  - Validation  │  │  - Enum Values  │
│  - Github      │  │  - Const Config │
└────────────────┘  └─────────────────┘
```

---

## 1. API Abstraction Layer

### VeracodeApiClient

**Location:** `src/clients/veracode-api-client.ts`

**Purpose:** Abstract Veracode REST API interactions, handling authentication, region detection, and error handling.

**Design:**

```typescript
interface HttpRequest {
  method: 'GET' | 'POST' | 'DELETE';
  url: string;
  headers: Record<string, string>;
  body?: string;
}

interface ApiResponse<T> {
  statusCode: number;
  data: T;
  headers: Record<string, string>;
}

class VeracodeApiClient {
  private region: 'US' | 'EU';
  private hostName: string;
  private authenticator: HmacAuthenticator;

  // Constructor: Detect region, store credentials
  constructor(
    apiId: string,
    apiKey: string,
    private logger: Logger = new ConsoleLogger(),
  ) {
    this.region = this.detectRegion(apiId);
    const { cleanId, cleanKey } = this.extractCredentials(apiId, apiKey);
    this.authenticator = new HmacAuthenticator(cleanId, cleanKey);
    this.hostName = this.getHostForRegion(this.region);
  }

  // Public API methods
  async getApplication(applicationName: string): Promise<Application> {
    const resource = {
      uri: '/appsec/v1/applications',
      query: { name: encodeURIComponent(applicationName), exact_match: true },
    };
    return this.get<Application>(resource);
  }

  async getFindings(applicationGuid: string, filters?: FindingsFilter): Promise<Finding[]> {
    const resource = {
      uri: `/appsec/v1/applications/${applicationGuid}/findings`,
      query: { size: 1000, ...filters },
    };
    return this.get<Finding[]>(resource);
  }

  async deleteSandbox(sandboxId: string): Promise<void> {
    const resource = {
      uri: `/appsec/v1/sandboxes/${sandboxId}`,
    };
    await this.delete(resource);
  }

  async registerBuild(buildPayload: BuildRegistration): Promise<BuildResponse> {
    const resource = {
      uri: '/v2/builds',
      body: buildPayload,
    };
    return this.post<BuildResponse>(resource);
  }

  // Protected internal methods
  protected async get<T>(resource: ApiResource): Promise<T> {
    const request = this.buildRequest('GET', resource);
    const response = await this.execute<T>(request);
    return response.data;
  }

  protected async post<T>(resource: ApiResource): Promise<T> {
    const request = this.buildRequest('POST', resource);
    const response = await this.execute<T>(request);
    return response.data;
  }

  protected async delete(resource: ApiResource): Promise<void> {
    const request = this.buildRequest('DELETE', resource);
    await this.execute<void>(request);
  }

  // Private implementation
  private buildRequest(method: string, resource: ApiResource): HttpRequest {
    const url = this.buildUrl(resource.uri, resource.query);
    const headers = this.authenticator.sign(method, resource.uri);
    return {
      method: method as 'GET' | 'POST' | 'DELETE',
      url,
      headers,
      body: resource.body ? JSON.stringify(resource.body) : undefined,
    };
  }

  private async execute<T>(request: HttpRequest): Promise<ApiResponse<T>> {
    try {
      const response = await fetch(request.url, {
        method: request.method,
        headers: request.headers,
        body: request.body,
      });

      if (!response.ok) {
        throw new VeracodeApiError(
          response.status,
          await response.text(),
          request.url,
        );
      }

      const data = await response.json();
      return { statusCode: response.status, data, headers: {} };
    } catch (error) {
      if (error instanceof VeracodeApiError) throw error;
      throw new VeracodeApiError(500, String(error), request.url);
    }
  }

  private detectRegion(apiId: string): 'US' | 'EU' {
    return apiId.startsWith('vera01ei-') ? 'EU' : 'US';
  }

  private extractCredentials(id: string, key: string): { cleanId: string; cleanKey: string } {
    const cleanId = id.includes('-') ? id.split('-')[1] : id;
    const cleanKey = key.includes('-') ? key.split('-')[1] : key;
    return { cleanId, cleanKey };
  }

  private getHostForRegion(region: 'US' | 'EU'): string {
    return region === 'EU' ? 'analysiscenter-eu.veracode.com' : 'analysiscenter.veracode.com';
  }

  private buildUrl(uri: string, query?: Record<string, unknown>): string {
    const url = new URL(`https://${this.hostName}${uri}`);
    if (query) {
      Object.entries(query).forEach(([key, value]) => {
        url.searchParams.append(key, String(value));
      });
    }
    return url.toString();
  }
}
```

**Testability:**
- Constructor allows injecting logger and authenticator
- Each method is independently testable
- Region detection abstracted and testable
- Error handling centralized and testable

**Benefits:**
- All region detection in one place (not duplicated 5 places)
- All auth in one place (not duplicated 5 places)
- Consistent error handling
- Easy to mock for testing

---

### GithubChecksClient

**Location:** `src/clients/github-checks-client.ts`

**Purpose:** Abstract GitHub Checks API interactions.

```typescript
interface ChecksConfig {
  owner: string;
  repo: string;
  checkRunId: number;
  token: string;
}

interface CheckAnnotation {
  path: string;
  startLine: number;
  endLine: number;
  annotationLevel: 'notice' | 'warning' | 'failure';
  message: string;
  title?: string;
}

interface CheckRunUpdate {
  status: 'queued' | 'in_progress' | 'completed';
  conclusion?: 'success' | 'failure' | 'neutral' | 'cancelled' | 'skipped' | 'timed_out' | 'action_required';
  output?: {
    title: string;
    summary: string;
    annotations: CheckAnnotation[];
  };
}

class GithubChecksClient {
  private octokit: Octokit;
  private config: ChecksConfig;

  constructor(config: ChecksConfig) {
    this.config = config;
    this.octokit = new Octokit({ auth: config.token });
  }

  async updateCheckRun(update: CheckRunUpdate): Promise<void> {
    try {
      await this.octokit.checks.update({
        owner: this.config.owner,
        repo: this.config.repo,
        check_run_id: this.config.checkRunId,
        status: update.status,
        ...(update.conclusion && { conclusion: update.conclusion }),
        output: update.output,
      });
    } catch (error) {
      throw new GithubApiError('Failed to update check run', error);
    }
  }

  async createCheckRun(params: CreateCheckParams): Promise<number> {
    try {
      const response = await this.octokit.checks.create({
        owner: this.config.owner,
        repo: this.config.repo,
        name: params.name,
        head_sha: params.headSha,
        status: 'in_progress',
      });
      return response.data.id;
    } catch (error) {
      throw new GithubApiError('Failed to create check run', error);
    }
  }
}
```

---

## 2. Business Services Layer

### VeracodeApplicationService

**Location:** `src/services/veracode-application.service.ts`

**Purpose:** Handle all application profile operations.

```typescript
class VeracodeApplicationService {
  constructor(
    private apiClient: VeracodeApiClient,
    private logger: Logger,
  ) {}

  async getApplicationByName(name: string): Promise<Application> {
    this.logger.info(`Retrieving application: ${name}`);

    try {
      const application = await this.apiClient.getApplication(name);
      this.logger.info(`Application found: ${application.id}`);
      return application;
    } catch (error) {
      if (error instanceof VeracodeApiError && error.statusCode === 404) {
        throw new ApplicationNotFoundError(name);
      }
      throw error;
    }
  }

  async validateApplicationExists(name: string): Promise<boolean> {
    try {
      await this.getApplicationByName(name);
      return true;
    } catch (error) {
      if (error instanceof ApplicationNotFoundError) {
        return false;
      }
      throw error;
    }
  }

  async getPolicyName(applicationName: string): Promise<string> {
    const app = await this.getApplicationByName(applicationName);
    if (!app.profile?.policies?.length) {
      throw new NoPoliciesFoundError(applicationName);
    }
    return app.profile.policies[0].name;
  }

  async removeSandbox(sandboxId: string): Promise<void> {
    this.logger.info(`Removing sandbox: ${sandboxId}`);
    await this.apiClient.deleteSandbox(sandboxId);
    this.logger.info(`Sandbox removed: ${sandboxId}`);
  }

  async trimSandboxes(applicationId: string, maxCount: number): Promise<number> {
    // Implementation
    // Returns number of sandboxes removed
  }
}
```

---

### VeracodeFindingsService

**Location:** `src/services/veracode-findings.service.ts`

**Purpose:** Retrieve and process findings data.

```typescript
class VeracodeFindingsService {
  constructor(
    private apiClient: VeracodeApiClient,
    private logger: Logger,
  ) {}

  async getApplicationFindings(applicationGuid: string): Promise<Finding[]> {
    this.logger.info(`Retrieving findings for application: ${applicationGuid}`);

    try {
      const findings = await this.apiClient.getFindings(applicationGuid);
      this.logger.info(`Found ${findings.length} findings`);
      return findings;
    } catch (error) {
      this.logger.error(`Failed to retrieve findings: ${error}`);
      throw error;
    }
  }

  async getUnmitigatedFindings(applicationGuid: string): Promise<Finding[]> {
    const findings = await this.getApplicationFindings(applicationGuid);
    return findings.filter(f => !f.is_mitigated);
  }

  async getPolicyViolatingFindings(applicationGuid: string): Promise<Finding[]> {
    const findings = await this.getApplicationFindings(applicationGuid);
    return findings.filter(f => f.violates_policy);
  }
}
```

---

### PipelineResultsService

**Location:** `src/services/pipeline-results.service.ts`

**Purpose:** Process pipeline scan results and generate check annotations.

```typescript
interface PipelineResultsConfig {
  lineNumberSlop: number;
  failOnPolicy: boolean;
  failOnError: boolean;
  filterType: FindingFilterType;
}

class PipelineResultsService {
  constructor(
    private findingsService: VeracodeFindingsService,
    private checksClient: GithubChecksClient,
    private filterFactory: FilterFactory,
    private config: PipelineResultsConfig,
    private logger: Logger,
  ) {}

  async preparePipelineResults(inputs: PipelineResultsInput): Promise<ProcessingResult> {
    this.logger.info('Processing pipeline results');

    // Load pipeline scan file
    const pipelineFindings = await this.loadPipelineScanFile(inputs.resultsFile);
    this.logger.info(`Pipeline findings: ${pipelineFindings.length}`);

    // Load filtered results
    const filteredFindings = await this.loadFilteredResultsFile(inputs.filteredResultsFile);
    this.logger.info(`Filtered findings: ${filteredFindings.length}`);

    // Get mitigated findings from Veracode platform
    const mitigatedFindings = await this.getMitigatedFindings(inputs.applicationId);
    this.logger.info(`Mitigated findings: ${mitigatedFindings.length}`);

    // Apply filter strategy
    const filter = this.filterFactory.create(this.config.filterType);
    const finalFindings = filter.filter(filteredFindings, mitigatedFindings);
    this.logger.info(`Final findings after filtering: ${finalFindings.length}`);

    // Convert to check annotations
    const annotations = this.convertToAnnotations(finalFindings);

    // Update check run
    const checkUpdate = this.buildCheckRunUpdate(annotations, pipelineFindings.length);
    await this.checksClient.updateCheckRun(checkUpdate);

    // Determine if should fail
    const shouldFail = this.shouldFailCheck(finalFindings);

    return {
      findingsCount: pipelineFindings.length,
      mitigatedCount: mitigatedFindings.length,
      finalCount: finalFindings.length,
      shouldFail,
      annotations,
    };
  }

  private async loadPipelineScanFile(filePath: string): Promise<Finding[]> {
    try {
      const content = await fs.readFile(filePath, 'utf-8');
      const data = JSON.parse(content);
      return data.findings || [];
    } catch (error) {
      throw new InvalidScanResultsError(`Invalid pipeline scan file: ${filePath}`, error);
    }
  }

  private convertToAnnotations(findings: Finding[]): CheckAnnotation[] {
    return findings.slice(0, 50).map(finding => ({
      path: finding.file_path,
      startLine: Math.max(1, finding.line - this.config.lineNumberSlop),
      endLine: Math.min(999999, finding.line + this.config.lineNumberSlop),
      annotationLevel: this.getSeverityLevel(finding.severity),
      message: finding.description,
      title: `${finding.cwe_id}: ${finding.issue_type}`,
    }));
  }

  private shouldFailCheck(findings: Finding[]): boolean {
    if (!this.config.failOnPolicy) return false;
    return findings.some(f => f.violates_policy && !f.is_mitigated);
  }

  private getSeverityLevel(severity: string): 'notice' | 'warning' | 'failure' {
    switch (severity?.toLowerCase()) {
      case 'critical':
      case 'high':
        return 'failure';
      case 'medium':
        return 'warning';
      default:
        return 'notice';
    }
  }
}
```

---

## 3. Filtering Strategy Pattern

### FindingFilter Interface

**Location:** `src/filters/finding-filter.interface.ts`

```typescript
interface FindingFilter {
  filter(findings: Finding[], context?: FilterContext): Finding[];
  name: string;
  description: string;
}

interface FilterContext {
  mitigatedFindings?: Finding[];
  policyFindings?: Finding[];
  newFindings?: Finding[];
}
```

### Concrete Filters

```typescript
// src/filters/policy-violation-filter.ts
class PolicyViolationFilter implements FindingFilter {
  name = 'policy_violations';
  description = 'Only findings that violate the security policy';

  filter(findings: Finding[]): Finding[] {
    return findings.filter(f => f.violates_policy === true);
  }
}

// src/filters/unmitigated-filter.ts
class UnmitigatedFilter implements FindingFilter {
  name = 'unmitigated_results';
  description = 'All findings that are not mitigated';

  filter(findings: Finding[], context: FilterContext): Finding[] {
    const mitigatedIds = new Set(context?.mitigatedFindings?.map(f => f.id) || []);
    return findings.filter(f => !mitigatedIds.has(f.id));
  }
}

// src/filters/new-findings-filter.ts
class NewFindingsFilter implements FindingFilter {
  name = 'new_findings';
  description = 'Only findings introduced in this commit';

  filter(findings: Finding[]): Finding[] {
    return findings.filter(f => f.is_new === true);
  }
}

// src/filters/filter-factory.ts
class FilterFactory {
  private filters: Map<string, FindingFilter>;

  constructor() {
    this.filters = new Map([
      ['policy_violations', new PolicyViolationFilter()],
      ['unmitigated_results', new UnmitigatedFilter()],
      ['new_findings', new NewFindingsFilter()],
      ['unmitigated_policy_violations', new UnmitigatedPolicyFilter()],
      ['new_policy_violations', new NewPolicyFilter()],
      ['all_results', new AllResultsFilter()],
    ]);
  }

  create(filterType: string): FindingFilter {
    const filter = this.filters.get(filterType);
    if (!filter) {
      throw new InvalidFilterError(filterType, Array.from(this.filters.keys()));
    }
    return filter;
  }

  listAvailable(): FindingFilter[] {
    return Array.from(this.filters.values());
  }
}
```

---

## 4. Error Hierarchy

**Location:** `src/errors/`

```typescript
// Base error
abstract class ActionError extends Error {
  abstract readonly severity: 'fatal' | 'error' | 'warning';
  abstract readonly code: string;
  constructor(message: string, public cause?: Error) {
    super(message);
    Object.setPrototypeOf(this, ActionError.prototype);
  }
}

// Veracode API errors
class VeracodeApiError extends ActionError {
  severity = 'error' as const;
  code = 'VERACODE_API_ERROR';
  constructor(
    public statusCode: number,
    message: string,
    public endpoint: string,
    cause?: Error,
  ) {
    super(`Veracode API error (${statusCode}): ${message}`, cause);
  }
}

class ApplicationNotFoundError extends ActionError {
  severity = 'error' as const;
  code = 'APPLICATION_NOT_FOUND';
  constructor(public appName: string) {
    super(`Application not found: ${appName}`);
  }
}

class NoPoliciesFoundError extends ActionError {
  severity = 'error' as const;
  code = 'NO_POLICIES_FOUND';
  constructor(public appName: string) {
    super(`No policies configured for application: ${appName}`);
  }
}

// Validation errors
class InvalidInputError extends ActionError {
  severity = 'error' as const;
  code = 'INVALID_INPUT';
  constructor(public field: string, public reason: string) {
    super(`Invalid input [${field}]: ${reason}`);
  }
}

// GitHub errors
class GithubApiError extends ActionError {
  severity = 'error' as const;
  code = 'GITHUB_API_ERROR';
  constructor(message: string, cause?: Error) {
    super(`GitHub API error: ${message}`, cause);
  }
}
```

---

## 5. Validation Strategy Pattern

```typescript
interface InputValidator {
  validate(inputs: Inputs): ValidationResult;
}

interface ValidationResult {
  isValid: boolean;
  errors: ValidationError[];
}

class PipelineResultsValidator implements InputValidator {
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

class ValidatorFactory {
  static create(action: string): InputValidator {
    switch (action) {
      case 'preparePipelineResults':
        return new PipelineResultsValidator();
      case 'preparePolicyResults':
        return new PolicyResultsValidator();
      case 'validatePolicyName':
        return new PolicyNameValidator();
      default:
        throw new InvalidActionError(action);
    }
  }
}
```

---

## 6. Dependency Injection Container

**Location:** `src/services/action-orchestrator.ts`

```typescript
class ActionOrchestrator {
  private apiClient: VeracodeApiClient;
  private checksClient: GithubChecksClient;
  private applicationService: VeracodeApplicationService;
  private findingsService: VeracodeFindingsService;
  private pipelineService: PipelineResultsService;

  constructor(inputs: Inputs) {
    // Create clients
    this.apiClient = new VeracodeApiClient(
      inputs.vid,
      inputs.vkey,
      new ActionCoreLogger(),
    );

    this.checksClient = new GithubChecksClient({
      owner: inputs.sourceRepository.split('/')[0],
      repo: inputs.sourceRepository.split('/')[1],
      checkRunId: inputs.checkRunId,
      token: inputs.token,
    });

    // Create services
    this.applicationService = new VeracodeApplicationService(
      this.apiClient,
      new ActionCoreLogger(),
    );

    this.findingsService = new VeracodeFindingsService(
      this.apiClient,
      new ActionCoreLogger(),
    );

    this.pipelineService = new PipelineResultsService(
      this.findingsService,
      this.checksClient,
      new FilterFactory(),
      {
        lineNumberSlop: inputs.lineNumberSlop,
        failOnPolicy: inputs.failChecksOnPolicy,
        failOnError: inputs.failChecksOnError,
        filterType: inputs.pipelineScanFlawFilter,
      },
      new ActionCoreLogger(),
    );
  }

  async execute(action: string, inputs: Inputs): Promise<void> {
    // Validate inputs
    const validator = ValidatorFactory.create(action);
    const validation = validator.validate(inputs);
    if (!validation.isValid) {
      throw new ValidationError('Invalid inputs', validation.errors);
    }

    // Execute action
    switch (action) {
      case 'preparePipelineResults':
        return this.pipelineService.preparePipelineResults({
          resultsFile: inputs.filteredResultsFile,
          filteredResultsFile: inputs.filteredResultsFile,
          applicationId: inputs.appname,
        });
      // ... other actions
    }
  }
}
```

---

## 7. Type Definitions

**Location:** `src/types/domain.ts`

```typescript
// Domain types that cross multiple services
export interface Finding {
  id: string;
  file_path: string;
  line: number;
  issue_type: string;
  cwe_id: string;
  severity: 'critical' | 'high' | 'medium' | 'low';
  description: string;
  is_mitigated: boolean;
  violates_policy: boolean;
  is_new: boolean;
}

export interface Application {
  id: string;
  guid: string;
  name: string;
  profile: {
    name: string;
    policies: Array<{ id: string; name: string }>;
  };
}

export type FindingFilterType =
  | 'all_results'
  | 'policy_violations'
  | 'unmitigated_results'
  | 'unmitigated_policy_violations'
  | 'new_findings'
  | 'new_policy_violations';
```

---

## Comparison: Before vs After

### Before (Procedural)
```typescript
export async function preparePipelineResults(inputs: Inputs) {
  const octokit = new Octokit({ auth: inputs.token });
  const application = await getApplicationByName(inputs.appname, inputs.vid, inputs.vkey);
  const findings = await getApplicationFindings(application.guid, inputs.vid, inputs.vkey);
  
  // Multiple if/else blocks for filtering
  let filteredFindings: Finding[];
  if (inputs.pipelineScanFlawFilter.includes('policy')) {
    filteredFindings = findings.filter(f => f.violates_policy);
  } else if (inputs.pipelineScanFlawFilter.includes('unmitigated')) {
    // ... different filtering logic
  }
  
  // Duplicated annotation conversion
  const annotations = findings.map(f => ({
    // ... repeated annotation logic
  }));
  
  // Duplicated check update logic
  await octokit.checks.update({ /* ... */ });
}
```

### After (OOP)
```typescript
async execute() {
  const orchestrator = new ActionOrchestrator(this.inputs);
  await orchestrator.execute('preparePipelineResults', this.inputs);
}

// All concerns separated
// - API calls: VeracodeApiClient
// - Application retrieval: VeracodeApplicationService
// - Findings retrieval: VeracodeFindingsService
// - Filtering: FilterFactory + strategy classes
// - Check updates: GithubChecksClient
// - Orchestration: ActionOrchestrator
```

---

## Testability Improvements

### Before (Hard to Test)
```typescript
// Hard to test without real API calls
await preparePipelineResults(inputs); // Makes real API calls
```

### After (Easy to Test)
```typescript
// Easy to inject mocks
const mockApiClient = new MockVeracodeApiClient();
const mockChecksClient = new MockGithubChecksClient();
const service = new PipelineResultsService(
  findingsService,
  mockChecksClient,
  new FilterFactory(),
  config,
);

// Test with controlled data
await service.preparePipelineResults(testInputs);
expect(mockChecksClient.updateCheckRun).toHaveBeenCalledWith(expectedUpdate);
```

