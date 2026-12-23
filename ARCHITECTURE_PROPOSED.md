# Proposed Architecture - Object-Oriented Design with 100% Coverage

## System Architecture Diagram

```mermaid
graph TD
    GHA["GitHub Actions Runtime"]
    
    GHA --> INDEX["src/index.ts<br/>(Entrypoint)"]
    INDEX --> MAIN["src/main.ts<br/>(Runner)"]
    MAIN --> ORCHv["ActionOrchestrator<br/>(Dependency Container)"]
    
    ORCHv --> |creates & injects| VALIDATORS["InputValidators<br/>(Strategy Pattern)<br/>- PipelineValidator<br/>- PolicyValidator<br/>- CredentialValidator"]
    
    ORCHv --> |creates & injects| SERVICES["Business Services<br/>(OOP Classes)"]
    
    SERVICES --> APP["VeracodeApplicationService<br/>(Injected DI)<br/>constructor(apiClient, logger)<br/>- getApplicationByName()<br/>- validateExists()<br/>- getPolicyName()<br/>- removeSandbox()"]
    
    SERVICES --> PIPE["PipelineResultsService<br/>(Injected DI)<br/>constructor(apiClient, checks,<br/>  filters, findings)<br/>- prepare()"]
    
    SERVICES --> POLICY["PolicyResultsService<br/>(Injected DI)<br/>constructor(apiClient, checks,<br/>  findings)<br/>- prepare()"]
    
    SERVICES --> FIND["VeracodeFindingsService<br/>(Injected DI)<br/>constructor(apiClient)<br/>- getFindings()<br/>- getUnmitigated()"]
    
    SERVICES --> POL["VeracodePolicyService<br/>(Injected DI)<br/>constructor(appService)<br/>- getPolicyName()"]
    
    SERVICES --> CHECK["CheckResultsService<br/>(Injected DI)<br/>constructor(checksClient)<br/>- updateCheck()<br/>- createCheck()"]
    
    APP --> |injected| APICLIENT["VeracodeApiClient<br/>(Abstraction)<br/>✓ Single source of truth<br/>✓ All region logic here<br/>✓ All cred logic here<br/>✓ All auth logic here<br/>✓ Consistent error handling"]
    
    PIPE --> |injected| APICLIENT
    FIND --> |injected| APICLIENT
    
    PIPE --> |injected| FILTERS["Finding Filters<br/>(Strategy Pattern)<br/>interface: FindingFilter<br/><br/>Implementations:<br/>- PolicyViolationFilter<br/>- UnmitigatedFilter<br/>- NewFindingsFilter<br/>- UnmitigatedPolicyFilter<br/>- NewPolicyFilter<br/>- AllResultsFilter"]
    
    PIPE --> |injected| CHECKSCLIENT["GithubChecksClient<br/>(Abstraction)<br/>constructor(config)<br/>- updateCheckRun()<br/>- createCheckRun()"]
    
    CHECK --> |uses| CHECKSCLIENT
    
    APICLIENT --> |creates| ERRORS["Custom Error Classes<br/>- ActionError (base)<br/>- VeracodeApiError<br/>- ApplicationNotFound<br/>- NoPoliciesFound<br/>- GithubApiError<br/>- ValidationError"]
    
    PIPE --> |injected| FILELOADER["FileLoader Interface<br/>(Abstraction)<br/>- loadScanResults()<br/>- loadFilteredResults()"]
    
    PIPE --> |injected| LOGGER["Logger Interface<br/>(Abstraction)<br/>- info()<br/>- error()<br/>- debug()"]
    
    VALIDATORS --> |uses| ERRORS
    
    APP --> |uses| ERRORS
    
    APICLIENT --> |calls| VAPI["Veracode API<br/>(External)<br/>via single client<br/>✓ Mocked in tests"]
    
    CHECKSCLIENT --> |calls| GHAPI["GitHub API<br/>(External)<br/>via Octokit<br/>✓ Mocked in tests"]
    
    FILELOADER --> |reads| FILES["Scan Result Files<br/>(Local)<br/>✓ Mocked in tests"]
    
    style GHA fill:#e1f5ff
    style INDEX fill:#fff3e0
    style MAIN fill:#fff3e0
    style ORCHv fill:#c8e6c9
    style VALIDATORS fill:#fff9c4
    style SERVICES fill:#b3e5fc
    style APP fill:#b3e5fc
    style PIPE fill:#b3e5fc
    style POLICY fill:#b3e5fc
    style FIND fill:#b3e5fc
    style POL fill:#b3e5fc
    style CHECK fill:#b3e5fc
    style APICLIENT fill:#a5d6a7
    style CHECKSCLIENT fill:#a5d6a7
    style FILTERS fill:#fff9c4
    style ERRORS fill:#ef9a9a
    style FILELOADER fill:#a5d6a7
    style LOGGER fill:#a5d6a7
    style VAPI fill:#bbdefb
    style GHAPI fill:#bbdefb
    style FILES fill:#ece2cc
```

## Key Improvements Highlighted

### ✅ **Major Improvements**

1. **Dependency Injection Everywhere**
   - All dependencies passed via constructor
   - Easy to inject mocks in tests
   - No hard-coded `new` keywords
   - Loose coupling throughout

2. **Single Responsibility Services**
   - Each service has one reason to change
   - Clear, focused methods
   - Easy to understand data flow
   - <100 lines per service

3. **Strategy Pattern for Filters**
   - 6 filter implementations (instead of 150+ if/else)
   - Each filter independently testable
   - Easy to add new filters
   - Open/closed principle (OCP)

4. **Abstraction Layer for APIs**
   - `VeracodeApiClient` - single source of truth
   - `GithubChecksClient` - GitHub abstraction
   - `FileLoader` interface - file I/O abstraction
   - `Logger` interface - logging abstraction

5. **Custom Error Hierarchy**
   - Type-safe error handling
   - Specific error types (not generic Error)
   - Easy to handle different failure modes
   - Better error recovery

6. **100% Test Coverage**
   - All dependencies mockable
   - 135-165 test cases
   - Every code path testable
   - Zero flakiness

### 📊 **Improvements Summary**

| Aspect | Current | Proposed | Improvement |
|--------|---------|----------|------------|
| **Architecture** | Procedural | OOP | Modular, composable |
| **Services** | 6 functions | 6 classes | Type-safe, testable |
| **Largest Service** | 493 lines | <100 lines | 80% reduction |
| **Filter Logic** | 150+ if/else | 6 classes | Clean, maintainable |
| **Duplication** | 200+ LOC | <20 LOC | 90% reduction |
| **Test Coverage** | 5% | 100% | +1900% |
| **Test Count** | 2 | 135-165 | +6700% |
| **Classes** | 0 | 15+ | Full OOP |
| **Mocking** | Impossible | Full support | Fully testable |
| **Extension** | Hard | Easy | Plugin-ready |

## Data Flow: Proposed Processing

```mermaid
sequenceDiagram
    participant GHA as GitHub Actions
    participant Main as main.ts
    participant Orch as ActionOrchestrator
    participant Val as InputValidator
    participant Service as PipelineService
    participant Filter as FindingFilter
    participant ApiClient as VeracodeApiClient
    participant Mock as Mock VeracodeAPI
    participant CheckClient as ChecksClient
    participant MockGh as Mock GitHub

    GHA->>Main: Invoke action
    Main->>Orch: new ActionOrchestrator(inputs)
    
    Orch->>Val: validate(inputs)
    Val-->>Orch: ValidationResult
    
    Orch->>Orch: Create services with DI
    
    Orch->>Service: execute('preparePipelineResults')
    
    Service->>ApiClient: get(findings)
    ApiClient->>Mock: Mocked call
    Mock-->>ApiClient: Mock findings
    ApiClient-->>Service: Findings[]
    
    Service->>Filter: filter(findings)
    Filter-->>Service: Filtered[]
    
    Service->>CheckClient: updateCheckRun()
    CheckClient->>MockGh: Mocked call
    MockGh-->>CheckClient: Success
    CheckClient-->>Service: Done
    
    Service-->>Orch: Result
    Orch-->>GHA: Done
    
    Note over ApiClient,Mock: ✓ All dependencies injected<br/>✓ All dependencies mockable<br/>✓ Full test coverage
```

## Component Interaction Diagram

```mermaid
graph TB
    subgraph "Dependency Container"
        ORCHv["ActionOrchestrator"]
    end
    
    subgraph "Client Abstractions"
        APICLIENT["VeracodeApiClient"]
        CHECKSCLIENT["GithubChecksClient"]
        FILELOADER["FileLoader"]
        LOGGER["Logger"]
    end
    
    subgraph "Business Services"
        APP["VeracodeApplicationService"]
        PIPE["PipelineResultsService"]
        FIND["VeracodeFindingsService"]
        POLICY["PolicyResultsService"]
    end
    
    subgraph "Strategies"
        FILTERS["FilterStrategy Interface"]
        PVF["PolicyViolationFilter"]
        UF["UnmitigatedFilter"]
        NF["NewFindingsFilter"]
    end
    
    subgraph "Error Handling"
        ERRORS["Custom Error Types"]
        VALERR["ValidationError"]
        APIERR["VeracodeApiError"]
        GHRERR["GithubApiError"]
    end
    
    ORCHv --> |injects| APICLIENT
    ORCHv --> |injects| CHECKSCLIENT
    ORCHv --> |injects| FILELOADER
    ORCHv --> |injects| LOGGER
    
    APP --> |uses| APICLIENT
    APP --> |uses| LOGGER
    
    PIPE --> |uses| APICLIENT
    PIPE --> |uses| CHECKSCLIENT
    PIPE --> |uses| FILTERS
    PIPE --> |uses| FILELOADER
    PIPE --> |uses| LOGGER
    
    FIND --> |uses| APICLIENT
    
    POLICY --> |uses| APICLIENT
    POLICY --> |uses| CHECKSCLIENT
    
    FILTERS --> PVF
    FILTERS --> UF
    FILTERS --> NF
    
    APICLIENT --> |throws| APIERR
    CHECKSCLIENT --> |throws| GHRERR
    
    style ORCHv fill:#c8e6c9
    style APICLIENT fill:#a5d6a7
    style CHECKSCLIENT fill:#a5d6a7
    style FILELOADER fill:#a5d6a7
    style LOGGER fill:#a5d6a7
    style APP fill:#b3e5fc
    style PIPE fill:#b3e5fc
    style FIND fill:#b3e5fc
    style POLICY fill:#b3e5fc
    style FILTERS fill:#fff9c4
    style PVF fill:#fff9c4
    style UF fill:#fff9c4
    style NF fill:#fff9c4
    style ERRORS fill:#ef9a9a
    style VALERR fill:#ef9a9a
    style APIERR fill:#ef9a9a
    style GHRERR fill:#ef9a9a
```

## Testing Architecture

```mermaid
graph TD
    TESTS["Test Suite<br/>(135-165 test cases)"]
    
    TESTS --> UNITTEST["Unit Tests<br/>(110+ tests)<br/>- Services (DI mocked)<br/>- Filters (pure logic)<br/>- Validators<br/>- Error classes"]
    
    TESTS --> INTTEST["Integration Tests<br/>(15-20 tests)<br/>- End-to-end flows<br/>- Mocked APIs<br/>- Real file I/O<br/>- Real error scenarios"]
    
    UNITTEST --> APIMOCK["Mock VeracodeApiClient<br/>- Inject into services<br/>- Control responses<br/>- Simulate errors"]
    
    UNITTEST --> GHCMOCK["Mock GithubChecksClient<br/>- Inject into services<br/>- Verify calls<br/>- Simulate failures"]
    
    UNITTEST --> FILTTEST["Filter Tests<br/>- Pure logic<br/>- No DI needed<br/>- 100% coverage<br/>per filter"]
    
    UNITTEST --> VALTEST["Validator Tests<br/>- Input combinations<br/>- Error scenarios<br/>- Edge cases"]
    
    INTTEST --> FLOW1["Pipeline Flow<br/>- Load files<br/>- Get findings<br/>- Filter<br/>- Create checks"]
    
    INTTEST --> FLOW2["Policy Flow<br/>- Get application<br/>- Get findings<br/>- Create checks"]
    
    style TESTS fill:#fff9c4
    style UNITTEST fill:#bbdefb
    style INTTEST fill:#c8e6c9
    style APIMOCK fill:#ffe0b2
    style GHCMOCK fill:#ffe0b2
    style FILTTEST fill:#ffe0b2
    style VALTEST fill:#ffe0b2
    style FLOW1 fill:#bbdefb
    style FLOW2 fill:#bbdefb
```

## Class Structure Example

```mermaid
classDiagram
    class VeracodeApiClient {
        -region: US|EU
        -apiId: string
        -apiKey: string
        -hostName: string
        +get(resource): T
        +post(resource): T
        +delete(resource): void
        -detectRegion(vid): string
        -extractCredentials(vid, vkey): void
        -buildHeaders(method, uri): headers
    }
    
    class VeracodeApplicationService {
        -apiClient: VeracodeApiClient
        -logger: Logger
        +getApplicationByName(name): Application
        +validateExists(name): boolean
        +getPolicyName(name): string
        +removeSandbox(id): void
    }
    
    class PipelineResultsService {
        -apiClient: VeracodeApiClient
        -checksClient: GithubChecksClient
        -filterFactory: FilterFactory
        -fileLoader: FileLoader
        -logger: Logger
        +prepare(inputs): Result
        -loadResults(file): Finding[]
        -applyFilter(findings): Finding[]
        -createAnnotations(findings): Annotation[]
    }
    
    class FindingFilter {
        +filter(findings): Finding[]
        name: string
    }
    
    class PolicyViolationFilter {
        +filter(findings): Finding[]
    }
    
    class UnmitigatedFilter {
        +filter(findings): Finding[]
    }
    
    class ActionError {
        #message: string
        #cause: Error
    }
    
    class VeracodeApiError {
        +statusCode: number
        +endpoint: string
    }
    
    VeracodeApplicationService --> VeracodeApiClient
    PipelineResultsService --> VeracodeApiClient
    PipelineResultsService --> FindingFilter
    PolicyViolationFilter --|> FindingFilter
    UnmitigatedFilter --|> FindingFilter
    VeracodeApiError --|> ActionError
```

## Migration Path Visualization

```mermaid
timeline
    title 4-Week Refactoring Timeline & Coverage Growth
    
    Week 1: Phase 1 - Foundation
        : Day 1-2: Extract VeracodeApiClient
        : Day 2-3: Create custom errors
        : Day 3-4: Test infrastructure
        : Day 4-5: Validation & testing
        : Coverage: 5% → 30%
    
    Week 2: Phase 2 - Core Services
        : Day 6-8: Application Service
        : Day 8-10: Findings Service
        : Day 10-12: Policy Service
        : Day 12-13: Filter Strategies
        : Coverage: 30% → 82%
    
    Week 3: Phase 3 - Complex Services
        : Day 13-15: Pipeline Results Service
        : Day 15-16: Policy Results Service
        : Day 16-17: Remaining components
        : Coverage: 82% → 95%
    
    Week 4: Phase 4 - Integration & Validation
        : Day 17-19: Input Validators
        : Day 19: Integration tests
        : Day 20: Final audit
        : Coverage: 95% → 100%
```

## Success Metrics - Before & After

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor':'#ff9999', 'secondaryColor':'#99ff99'}}}%%
graph LR
    subgraph Metrics["📊 Code Quality Improvements"]
        LOC["LOC<br/>1867 → 1500"]
        DUP["Duplication<br/>200+ → <20"]
        FUNC["Functions<br/>493 → <100"]
        COV["Coverage<br/>5% → 100%"]
        TEST["Tests<br/>2 → 165"]
        MOCK["Mocking<br/>0% → 100%"]
    end
    
    style LOC fill:#ffcccc
    style DUP fill:#ffcccc
    style FUNC fill:#ffcccc
    style COV fill:#ccffcc
    style TEST fill:#ccffcc
    style MOCK fill:#ccffcc
```

**Detailed Comparison:**

| Metric | Current | Proposed | Improvement |
|--------|---------|----------|------------|
| **Lines of Code** | 1,867 | 1,500-1,600 | -300 LOC (-16%) |
| **Duplication** | 200+ LOC | <20 LOC | -90% |
| **Largest Function** | 493 lines | <100 lines | -80% |
| **Test Coverage** | 5% | 100% | +1900% |
| **Test Count** | 2 | 135-165 | +6700% |
| **Mocking Support** | 0% | 100% | Full support |
| **Classes** | 0 | 15+ | Complete OOP |
| **Code Quality** | Low | High | ✅ Excellent |
| **Maintainability** | Difficult | Clear | ✅ Easy |
| **Testability** | Impossible | Full DI | ✅ Complete |

## Key Benefits Summary

### ✅ **Testability**
- **Before:** Impossible to unit test (5% coverage)
- **After:** 100% coverage with full DI support

### ✅ **Maintainability**
- **Before:** 493-line monolithic functions
- **After:** <100-line focused services

### ✅ **Code Duplication**
- **Before:** 200+ LOC duplicated (10% of codebase)
- **After:** <20 LOC duplicated (<2% of codebase)

### ✅ **Extensibility**
- **Before:** Hard to add new filters or actions
- **After:** Easy plugin-based architecture

### ✅ **Error Handling**
- **Before:** Generic Error throws everywhere
- **After:** Type-safe custom error hierarchy

### ✅ **Code Organization**
- **Before:** 0 classes, procedural functions
- **After:** 15+ classes following SOLID principles

## Architecture Principles Used

```mermaid
graph LR
    S["SOLID<br/>Principles"]
    
    S --> SRP["Single<br/>Responsibility<br/>Each class has<br/>one reason<br/>to change"]
    
    S --> OCP["Open/<br/>Closed<br/>Open for extension<br/>Closed for<br/>modification"]
    
    S --> LSP["Liskov<br/>Substitution<br/>Subtypes are<br/>substitutable<br/>for base"]
    
    S --> ISP["Interface<br/>Segregation<br/>Many specific<br/>interfaces<br/>not one general"]
    
    S --> DIP["Dependency<br/>Inversion<br/>Depend on<br/>abstractions<br/>not details"]
    
    SRP --> APP["VeracodeApplicationService<br/>Only app operations"]
    SRP --> FIND["VeracodeFindingsService<br/>Only findings"]
    
    OCP --> FILTERS["FindingFilter Interface<br/>Add new filters<br/>without changing<br/>existing code"]
    
    DIP --> APICLIENT["VeracodeApiClient<br/>Abstraction<br/>Easy to inject<br/>different implementations"]
    
    style S fill:#fff9c4
    style SRP fill:#a5d6a7
    style OCP fill:#a5d6a7
    style LSP fill:#a5d6a7
    style ISP fill:#a5d6a7
    style DIP fill:#a5d6a7
    style APP fill:#bbdefb
    style FIND fill:#bbdefb
    style FILTERS fill:#bbdefb
    style APICLIENT fill:#bbdefb
```

