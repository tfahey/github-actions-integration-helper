# Architecture Diagrams: Current vs Proposed

## Diagram 1: Current Procedural Architecture

### High-Level Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│                    GitHub Actions Runtime                          │
│                                                                     │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
                    ┌──────▼─────────┐
                    │  src/index.ts  │
                    │   void run()   │
                    └──────┬─────────┘
                           │
              ┌────────────▼────────────┐
              │  src/main.ts            │
              │  Procedural Dispatcher  │
              │                         │
              │  switch (action) {      │
              │    case A: ...          │
              │    case B: ...          │
              │    ...8 cases...        │
              │  }                      │
              └────────────┬────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
   ┌────▼─────┐  ┌────────▼────────┐  ┌──────▼──────┐
   │ Validation│  │   Input         │  │   Services  │
   │ Functions │  │   Parsing       │  │  (6 modules)│
   │           │  │                 │  │             │
   │ 5x funcs  │  │ src/inputs.ts   │  │ Procedural  │
   │ with typo │  │ 144 lines       │  │ Functions   │
   └───────────┘  └─────────────────┘  └──────┬──────┘
                                               │
                        ┌──────────────────────┼──────────────────────┐
                        │                      │                      │
                   ┌────▼─────┐          ┌────▼──────┐         ┌──────▼─────┐
                   │Application│          │ Pipeline  │         │ Policy     │
                   │Service    │          │ Results   │         │ Results    │
                   │ 493 lines │          │ 461 lines │         │ 202 lines  │
                   │           │          │           │         │            │
                   │ - Complex │          │ - 150+LOC │         │ - Mixed    │
                   │ - Mixed   │          │   filters │         │   concerns │
                   │   concerns│          │ - Complex │         │ - Direct   │
                   │ - Direct  │          │   logic   │         │   API calls│
                   │   API     │          │ - Tight   │         └────────────┘
                   │   calls   │          │   coupling│
                   └────┬──────┘          └────┬──────┘
                        │                      │
                        │                      │
                        ├──────────────────────┼──────────────────────┐
                        │                      │                      │
                   ┌────▼─────┐          ┌────▼──────┐         ┌──────▼──────┐
                   │ Findings  │          │  Check    │         │  API Layer  │
                   │ Service   │          │  Service  │         │             │
                   │ 79 lines  │          │ 34 lines  │         │http-request │
                   │           │          │           │         │ (114 lines) │
                   │ - Gets    │          │ - Updates │         │             │
                   │   findings│          │ - Creates │         │ - GET       │
                   │   from    │          │ - Updates │         │ - POST      │
                   │   API     │          │   checks  │         │ - DELETE    │
                   │           │          │           │         │             │
                   │           │          │           │         │ 3x DUPED    │
                   │           │          │           │         │ functions   │
                   └───────────┘          └───────────┘         └──────┬──────┘
                                                                       │
                                                 ┌─────────────────────┤
                                                 │                     │
                                            ┌────▼──────┐      ┌──────▼────┐
                                            │ Veracode- │      │veracode-  │
                                            │hmac.ts    │      │API        │
                                            │(60 lines) │      │Endpoints  │
                                            │           │      │           │
                                            │ HMAC      │      │ Tight     │
                                            │Auth       │      │ Coupling  │
                                            └───────────┘      └───────────┘
                                                 │
                                        ┌────────┴────────────┐
                                        │                     │
                                   ┌────▼────┐          ┌─────▼─────┐
                                   │Veracode │          │  GitHub   │
                                   │  API    │          │   API     │
                                   │ (actual)│          │ (Octokit) │
                                   └─────────┘          └───────────┘
```

### Detailed Service Architecture (Current)

```
                   ┌────────────────────────────────────┐
                   │   Business Logic Layer             │
                   │   (Procedural Functions)           │
                   └────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   APPLICATION          PIPELINE            POLICY
   SERVICE              RESULTS             RESULTS
   493 LOC              SERVICE             SERVICE
                        461 LOC             202 LOC
        │                   │                   │
        │ Direct            │ Direct            │ Direct
        │ calls             │ calls             │ calls
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
                   ┌────────▼────────┐
                   │   API Layer     │
                   │  (Duplicated)   │
                   │                 │
                   │ 3 Functions:    │
                   │ - getResource   │
                   │ - postResource  │
                   │ - deleteResource│
                   │                 │
                   │ All do:         │
                   │ - Region detect │
                   │ - Cred extract  │
                   │ - URL build     │
                   │ - Auth header   │
                   │ - Fetch call    │
                   │ - Parse response│
                   │                 │
                   │ [DUPLICATED!]   │
                   │ [DUPLICATED!]   │
                   │ [DUPLICATED!]   │
                   └────────┬────────┘
                            │
                 ┌──────────┴──────────┐
                 │                     │
             VERACODE API          GITHUB API
             (External)            (External)
```

### Data Flow: Pipeline Processing (Current)

```
START: Pipeline Scan Results
│
▼
─────────────────────────────────────────────────────
  src/main.ts
  Parse inputs
─────────────────────────────────────────────────────
│
▼
─────────────────────────────────────────────────────
  src/inputs.ts (144 LOC)
  - Parse GitHub Actions inputs
  - Type conversion
  - Basic validation
─────────────────────────────────────────────────────
│
▼
─────────────────────────────────────────────────────
  main.ts switch statement
  Route to: preparePipelineResults()
─────────────────────────────────────────────────────
│
▼
─────────────────────────────────────────────────────
  pipeline-results-service.ts (461 LOC)
  
  1. Load pipeline_results.json from file
     (uses fs/promises directly)
  
  2. Load filtered_results.json from file
     (uses fs/promises directly)
  
  3. Call Veracode API for findings
     (via http-request → veracode-hmac)
  
  4. FILTER FINDINGS (150+ LOC if/else)
     if (pipelineScanFlawFilter.includes('policy'))
       → filter = policy violations
     else if (includes 'unmitigated')
       → filter = unmitigated only
     else if (includes 'new')
       → filter = new findings only
     else if (includes 'unmitigated_policy')
       → filter = unmitigated policy violations
     ... etc
  
  5. Build annotations
     for each finding:
       → create annotation object
       → add to array (max 50)
  
  6. Create Checks.update() call
     (using Octokit directly)
     
  7. Call GitHub API
     (Octokit.checks.update())
─────────────────────────────────────────────────────
│
▼
─────────────────────────────────────────────────────
  GitHub PR Check
  Annotations displayed in PR
─────────────────────────────────────────────────────
```

### Tight Coupling Example

```
ApplicationService has hard dependency on:
  │
  ├─→ http-request.ts
  │   ├─→ Direct fetch() calls (can't mock)
  │   ├─→ Direct HMAC auth (mixed concerns)
  │   └─→ Direct error throws (generic Error)
  │
  ├─→ Octokit (direct import)
  │   └─→ new Octokit({ auth: token })  ← Can't inject mock
  │
  ├─→ fs/promises (direct import)
  │   └─→ Direct file reads/writes (can't mock)
  │
  └─→ @actions/core (global singleton)
      └─→ core.setFailed(), core.info() (can't intercept)

Result: Can't unit test without actual API calls and files!
```

---

## Diagram 2: Proposed OOP Architecture

### High-Level Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│                    GitHub Actions Runtime                          │
│                                                                     │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
                    ┌──────▼──────────────┐
                    │  src/index.ts       │
                    │   void run()        │
                    └──────┬──────────────┘
                           │
              ┌────────────▼─────────────────────┐
              │  ActionOrchestrator              │
              │  (Main Service Container)        │
              │                                  │
              │  - Creates all dependencies     │
              │  - Injects into services        │
              │  - Routes to handlers           │
              └────────────┬─────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
    ┌───▼──────────┐  ┌────▼──────────┐  ┌──▼─────────────────┐
    │  Validation  │  │  Input        │  │  Business Services │
    │  Strategies  │  │  Validators   │  │  (OOP Classes)     │
    │              │  │               │  │                    │
    │InputValidator│  │- Pipeline     │  │VeracodeApplication │
    │Interface     │  │  Results      │  │ VeracodeFindings   │
    │              │  │- Policy       │  │PipelineResults     │
    │Implementations│ │  Results      │  │PolicyResults       │
    │              │  │- Credentials  │  │CheckResults        │
    └──────────────┘  │               │  └──────────┬─────────┘
                      └───────────────┘             │
                                                    │
                         ┌──────────────────────────┤
                         │                          │
                    ┌────▼──────────┐         ┌─────▼─────────┐
                    │  Clients       │         │  Filters      │
                    │  (Abstraction) │         │  (Strategy)   │
                    │                │         │               │
                    │VeracodeAPI    │         │FindingFilter  │
                    │GithubChecks    │         │(interface)    │
                    │                │         │               │
                    │ - Testable     │         │Implementations│
                    │ - Mockable     │         │               │
                    │ - No duplication│        │- PolicyViolation
                    │                │         │- Unmitigated  │
                    └────┬───────────┘         │- NewFindings  │
                         │                     │- etc.         │
                         │                     └───────────────┘
                         │
                    ┌────▼──────────┐
                    │  Error Classes │
                    │                │
                    │ActionError     │
                    │├─VeracodeError │
                    │├─ GithubError  │
                    │└─ Validation   │
                    │   Error        │
                    │                │
                    │ - Type-safe    │
                    │ - Specific     │
                    │ - Recoverable  │
                    └────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
   ┌────▼─────┐  ┌──────▼─────┐  ┌──────▼──────┐
   │ Veracode │  │   GitHub   │  │   Error     │
   │   API    │  │    API     │  │  Recovery   │
   │ (actual) │  │ (Octokit)  │  │   Layer     │
   └──────────┘  └────────────┘  └─────────────┘
```

### Detailed Service Architecture (Proposed)

```
                   ┌────────────────────────────────────┐
                   │    Dependency Injection            │
                   │  ActionOrchestrator                │
                   │  (Creates & wires dependencies)    │
                   └────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   APPLICATION          PIPELINE            POLICY
   SERVICE              RESULTS             RESULTS
   (Class)              SERVICE             SERVICE
   Injected:            (Class)             (Class)
   - ApiClient          Injected:           Injected:
   - Logger             - ApiClient         - ApiClient
   - ErrorHandler       - Findings          - Filters
                        - Checks            - Logger
                        - Filters
                        - Logger

        │                   │                   │
        │ Uses injected      │ Uses injected     │ Uses injected
        │ dependencies       │ dependencies      │ dependencies
        │ (testable)         │ (testable)        │ (testable)
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
                   ┌────────▼────────────────┐
                   │   VeracodeApiClient     │
                   │   (Abstraction/Client)  │
                   │                         │
                   │ Methods:                │
                   │ - get<T>()              │
                   │ - post<T>()             │
                   │ - delete()              │
                   │                         │
                   │ Encapsulates:           │
                   │ ✓ Region detection      │
                   │ ✓ Auth header build     │
                   │ ✓ Credential extract    │
                   │ ✓ URL building          │
                   │ ✓ Error handling        │
                   │                         │
                   │ [NO DUPLICATION]        │
                   │ [TESTABLE]              │
                   │ [MOCKABLE]              │
                   └────────┬────────────────┘
                            │
                 ┌──────────┴──────────┐
                 │                     │
             VERACODE API          GITHUB API
             (External)            (External)
```

### Data Flow: Pipeline Processing (Proposed)

```
START: Pipeline Scan Results
│
▼
─────────────────────────────────────────────────────
  src/index.ts → src/main.ts
  Create ActionOrchestrator with inputs
─────────────────────────────────────────────────────
│
▼
─────────────────────────────────────────────────────
  InputValidator.validate()
  - Type-safe validation
  - Returns ValidationResult with errors
  - Throws if invalid
─────────────────────────────────────────────────────
│
▼
─────────────────────────────────────────────────────
  ActionOrchestrator.execute()
  Route to: PipelineResultsService.prepare()
─────────────────────────────────────────────────────
│
▼
─────────────────────────────────────────────────────
  PipelineResultsService (Injected Dependencies)
  
  1. Load pipeline_results.json
     (via injected FileLoader)
  
  2. Load filtered_results.json
     (via injected FileLoader)
  
  3. Get findings from Veracode
     (via injected VeracodeApiClient)
  
  4. APPLY FILTER STRATEGY
     filter = FilterFactory.create(filterType)
     finalFindings = filter.filter(findings)
     
     [Clean, testable, extensible]
  
  5. Build annotations
     (via injected AnnotationBuilder)
  
  6. Update GitHub checks
     (via injected GithubChecksClient)
─────────────────────────────────────────────────────
│
▼
─────────────────────────────────────────────────────
  GitHub PR Check
  Annotations displayed in PR
─────────────────────────────────────────────────────
```

### Dependency Injection Pattern (Proposed)

```
Before (Tight Coupling):
┌─────────────────────────────────────────┐
│ApplicationService                       │
│                                         │
│ directly calls:                         │
│  - http.getResourceByAttribute()        │
│  - new Octokit({ auth: token })         │
│  - fs.readFile()                        │
│  - core.setFailed()                     │
│                                         │
│ [Can't test without real API calls!]    │
└─────────────────────────────────────────┘

After (Dependency Injection):
┌──────────────────────────────────────────────────┐
│ VeracodeApplicationService                       │
│                                                  │
│ constructor(                                     │
│   private apiClient: VeracodeApiClient,  ◄─ DI  │
│   private logger: Logger,                ◄─ DI  │
│ ) {}                                             │
│                                                  │
│ All dependencies passed in:                      │
│  → Can inject real implementations              │
│  → Can inject mocks for testing                 │
│  → Can inject different loggers                 │
│  → Easy to extend with new clients              │
│                                                  │
│ [Highly testable!]                              │
└──────────────────────────────────────────────────┘
```

### Strategy Pattern: Finding Filters (Proposed)

```
Before (150+ LOC if/else):
─────────────────────────────────────────
if (filter.includes('policy')) {
  // 20 lines of filter logic
} else if (filter.includes('unmitigated')) {
  // 20 lines of filter logic
} else if (filter.includes('new')) {
  // 20 lines of filter logic
} else if (filter.includes('unmitigated_policy')) {
  // 20 lines of filter logic
} // ... etc (150+ LOC total)
─────────────────────────────────────────

After (Strategy Pattern):
─────────────────────────────────────────
interface FindingFilter {
  filter(findings: Finding[]): Finding[];
}

class PolicyViolationFilter implements FindingFilter {
  filter(findings): Finding[] {
    return findings.filter(f => f.violates_policy);
  }
}

class UnmitigatedFilter implements FindingFilter {
  filter(findings): Finding[] {
    return findings.filter(f => !f.is_mitigated);
  }
}

class NewFindingsFilter implements FindingFilter {
  filter(findings): Finding[] {
    return findings.filter(f => f.is_new);
  }
}

// Usage (clean):
const filter = FilterFactory.create(filterType);
const finalFindings = filter.filter(findings);
─────────────────────────────────────────

Result:
  ✓ Testable: Each filter tested independently
  ✓ Maintainable: Easy to understand each strategy
  ✓ Extensible: Add new filters without changing existing code
  ✓ Reusable: Filters can be composed/combined
```

---

## Comparison Matrix: Current vs Proposed

```
┌─────────────────────────┬──────────────────┬──────────────────┐
│ Aspect                  │ Current          │ Proposed         │
├─────────────────────────┼──────────────────┼──────────────────┤
│ Architecture            │ Procedural       │ Object-Oriented  │
│ Dependency Style        │ Hard-coded       │ Injected         │
│ Code Duplication        │ 200+ LOC         │ ~20 LOC          │
│ Largest Service         │ 493 lines        │ <100 lines       │
│ Filter Logic            │ 150+ if/else     │ 6 classes        │
│ Test Coverage           │ 5%               │ 100%             │
│ Test Count              │ 2 tests          │ 135-165 tests    │
│ Error Handling          │ Generic Error    │ Custom types     │
│ Testability             │ Very Hard        │ Very Easy        │
│ Mockability             │ Impossible       │ Full support     │
│ Extensibility           │ Hard             │ Easy             │
│ Maintainability         │ Difficult        │ Clear            │
│ Performance             │ 2-3s typical     │ 2-3s (same)      │
│ Breaking Changes        │ N/A              │ None (backward   │
│                         │                  │ compatible)      │
└─────────────────────────┴──────────────────┴──────────────────┘
```

---

## Migration Path Overview

```
Phase 1: Foundation (Days 1-5)
┌─────────────────────────────────────┐
│ ✓ Create VeracodeApiClient          │
│ ✓ Create custom errors              │
│ ✓ Create test infrastructure        │
│ → 25-35 tests, 65% coverage gain    │
└─────────────────────────────────────┘
              │
              ▼
Phase 2: Core Services (Days 6-10)
┌─────────────────────────────────────┐
│ ✓ Refactor Application Service      │
│ ✓ Refactor Findings Service         │
│ ✓ Refactor Policy Service           │
│ → 110-120 tests, 82% coverage       │
└─────────────────────────────────────┘
              │
              ▼
Phase 3: Complex & Strategies (11-16)
┌─────────────────────────────────────┐
│ ✓ Extract Filter Strategies         │
│ ✓ Refactor Pipeline Results         │
│ ✓ Refactor Policy Results           │
│ → 190-220 tests, 95% coverage       │
└─────────────────────────────────────┘
              │
              ▼
Phase 4: Integration & Validation (17-20)
┌─────────────────────────────────────┐
│ ✓ Create Input Validators           │
│ ✓ Integration Tests                 │
│ ✓ Final Coverage Audit              │
│ → 240-280 tests, 100% coverage      │
└─────────────────────────────────────┘
              │
              ▼
        ✓ COMPLETE
     100% Coverage
   Fully OOP, Testable
      Code Ready for
      Production +
      Future Features
```

