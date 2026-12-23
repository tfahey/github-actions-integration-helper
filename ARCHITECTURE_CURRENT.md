# Current Architecture - Procedural Design

## System Architecture Diagram

```mermaid
graph TD
    GHA["GitHub Actions Runtime"]
    
    GHA --> INDEX["src/index.ts<br/>(Entrypoint)"]
    INDEX --> MAIN["src/main.ts<br/>(Router - Switch Statement)"]
    
    MAIN --> |action case| INPUT["src/inputs.ts<br/>(Parse & Validate)"]
    INPUT --> |returns Inputs| MAIN
    
    MAIN --> |routes to| SERVICES["Business Services<br/>(Procedural Functions)"]
    
    SERVICES --> APP["application-service.ts<br/>(493 lines)<br/>- getApplicationByName<br/>- validatePolicy<br/>- removeSandbox<br/>- trimSandboxes<br/>- registerBuild"]
    
    SERVICES --> PIPE["pipeline-results-service.ts<br/>(461 lines)<br/>- Load pipeline results<br/>- Load filtered results<br/>- Get findings<br/>- Filter findings<br/>  (150+ LOC if/else)<br/>- Create annotations<br/>- Update checks"]
    
    SERVICES --> POLICY["policy-results-service.ts<br/>(202 lines)<br/>- Load policy results<br/>- Get findings<br/>- Create annotations<br/>- Update checks"]
    
    SERVICES --> FIND["findings-service.ts<br/>(79 lines)<br/>- getApplicationFindings"]
    
    SERVICES --> POL["policy-service.ts<br/>(17 lines)<br/>- getPolicyNameByProfileName"]
    
    SERVICES --> CHECK["check-service.ts<br/>(34 lines)<br/>- updateChecks<br/>- createChecks"]
    
    APP --> |direct calls| HTTPREQ["http-request.ts<br/>(114 lines)<br/>3 Functions:<br/>- getResourceByAttribute<br/>- deleteResourceById<br/>- postResourceByAttribute<br/><br/>Issues:<br/>❌ 3x Duplication<br/>❌ Region detect repeated<br/>❌ Cred extract repeated<br/>❌ URL building repeated<br/>❌ Auth header repeated<br/>❌ Error handling scattered"]
    
    PIPE --> |direct calls| HTTPREQ
    POLICY --> |direct calls| HTTPREQ
    FIND --> |direct calls| HTTPREQ
    
    HTTPREQ --> |imports| HMAC["veracode-hmac.ts<br/>(60 lines)<br/>- calculateAuthorizationHeader"]
    
    APP --> |direct import| OCTOKIT["Octokit<br/>(Hard-coded)<br/>- new Octokit()<br/>- checks.update<br/>- checks.create"]
    
    PIPE --> |direct import| OCTOKIT
    POLICY --> |direct import| OCTOKIT
    CHECK --> |direct import| OCTOKIT
    
    PIPE --> |direct import| FS["fs/promises<br/>(Direct file I/O)<br/>- readFile<br/>- writeFile"]
    POLICY --> |direct import| FS
    
    APP --> |direct import| CORE["@actions/core<br/>(Global)<br/>- core.setFailed<br/>- core.info<br/>- core.warning"]
    
    PIPE --> |direct import| CORE
    POLICY --> |direct import| CORE
    CHECK --> |direct import| CORE
    
    HTTPREQ --> |calls| VAPI["Veracode API<br/>(External)<br/>- /applications<br/>- /findings<br/>- /sandboxes<br/>- /builds"]
    
    OCTOKIT --> |calls| GHAPI["GitHub API<br/>(External)<br/>- checks.create<br/>- checks.update<br/>- repos.get"]
    
    PIPE --> |reads/writes| FILES["Scan Result Files<br/>(Local)<br/>- pipeline_results.json<br/>- filtered_results.json<br/>- results URL file"]
    
    APP -.-> |tight coupling| HTTPREQ
    PIPE -.-> |tight coupling| HTTPREQ
    FIND -.-> |tight coupling| HTTPREQ
    
    style GHA fill:#e1f5ff
    style INDEX fill:#fff3e0
    style MAIN fill:#fff3e0
    style INPUT fill:#f3e5f5
    style SERVICES fill:#f3e5f5
    style APP fill:#ffe0b2
    style PIPE fill:#ffe0b2
    style POLICY fill:#ffe0b2
    style FIND fill:#ffe0b2
    style POL fill:#ffe0b2
    style CHECK fill:#ffe0b2
    style HTTPREQ fill:#ffccbc
    style HMAC fill:#ffccbc
    style OCTOKIT fill:#c8e6c9
    style FS fill:#c8e6c9
    style CORE fill:#c8e6c9
    style VAPI fill:#bbdefb
    style GHAPI fill:#bbdefb
    style FILES fill:#ece2cc
```

## Key Issues Highlighted

### 🔴 **Critical Issues**

1. **Duplication in API Layer**
   - 3 functions in `http-request.ts` with identical structure
   - Region detection repeated 3 times
   - Credential extraction repeated 3 times
   - URL building logic scattered
   - Auth header calculation duplicated

2. **Large Monolithic Functions**
   - `application-service.ts`: 493 lines with mixed concerns
   - `pipeline-results-service.ts`: 461 lines with complex filtering
   - `policy-results-service.ts`: 202 lines of business logic

3. **Tight Coupling**
   - All services directly call `http-request.ts`
   - Direct `new Octokit()` instantiation (can't mock)
   - Direct `fs/promises` calls (can't mock)
   - Hard-coded dependency on `@actions/core`

4. **Testing Impossibility**
   - 95% of code is untested
   - Can't unit test without real API calls
   - Can't mock external dependencies
   - No dependency injection

5. **Filter Logic Nightmare**
   - 150+ lines of nested if/else in `pipeline-results-service.ts`
   - 6 different filtering strategies in one place
   - Hard to maintain and extend
   - Hard to test individual filters

### 📊 **Code Statistics**

| Metric | Value |
|--------|-------|
| Total LOC | 1,867 |
| Largest Service | 493 lines |
| Duplicated Code | 200+ LOC |
| Filter Logic | 150+ LOC if/else |
| Test Coverage | 5% |
| Test Count | 2 |
| Services | 6 |
| Classes | 0 (procedural) |
| External Dependencies | 3 (direct) |

## Data Flow: Current Processing

```mermaid
sequenceDiagram
    participant GHA as GitHub Actions
    participant Main as main.ts
    participant Input as inputs.ts
    participant Service as Service Layer
    participant HTTP as http-request.ts
    participant HMAC as veracode-hmac.ts
    participant Octokit as Octokit
    participant VApi as Veracode API
    participant GhApi as GitHub API
    participant FS as fs/promises

    GHA->>Main: Invoke action
    Main->>Input: parseInputs()
    Input-->>Main: Inputs object
    
    Main->>Service: Call preparePipelineResults()
    
    Service->>FS: readFile(pipeline_results.json)
    FS-->>Service: file content
    
    Service->>FS: readFile(filtered_results.json)
    FS-->>Service: file content
    
    Service->>HTTP: getResourceByAttribute()
    HTTP->>HMAC: calculateAuthorizationHeader()
    HMAC-->>HTTP: auth header
    HTTP->>VApi: GET /findings
    VApi-->>HTTP: findings JSON
    HTTP-->>Service: parsed findings
    
    Note over Service: 150+ LOC<br/>if/else filtering
    
    Service->>Service: Filter findings
    Service->>Service: Build annotations
    
    Service->>Octokit: new Octokit()
    Service->>Octokit: checks.update()
    Octokit->>GhApi: POST /check-runs
    GhApi-->>Octokit: response
    
    Octokit-->>Service: success
    Service-->>GHA: Done
```

## Dependency Graph

```mermaid
graph LR
    Main["main.ts"]
    Input["inputs.ts"]
    AppSvc["application-service.ts"]
    PipeSvc["pipeline-results-service.ts"]
    FindSvc["findings-service.ts"]
    CheckSvc["check-service.ts"]
    HTTP["http-request.ts"]
    HMAC["veracode-hmac.ts"]
    
    Main --> Input
    Main --> AppSvc
    Main --> PipeSvc
    
    AppSvc --> HTTP
    AppSvc --> Octokit["Octokit"]
    
    PipeSvc --> HTTP
    PipeSvc --> Octokit
    PipeSvc --> CheckSvc
    PipeSvc --> FindSvc
    PipeSvc --> FS["fs/promises"]
    
    FindSvc --> HTTP
    
    HTTP --> HMAC
    HTTP --> Octokit
    
    style Main fill:#fff9c4
    style AppSvc fill:#ffccbc
    style PipeSvc fill:#ffccbc
    style HTTP fill:#ef9a9a
    style Octokit fill:#ce93d8
    style FS fill:#a5d6a7
```

## Issues Summary

### ❌ **What's Wrong**

| Issue | Impact | Severity |
|-------|--------|----------|
| **No Dependency Injection** | Can't unit test without real APIs | 🔴 CRITICAL |
| **Procedural Design** | Hard to extend and maintain | 🔴 CRITICAL |
| **200+ LOC Duplication** | Code maintenance nightmare | 🟠 HIGH |
| **150+ LOC if/else Filters** | Hard to add new filters | 🟠 HIGH |
| **Monolithic Functions** | Difficult to understand | 🟠 HIGH |
| **5% Test Coverage** | No regression detection | 🔴 CRITICAL |
| **Tight Coupling** | Can't evolve architecture | 🟠 HIGH |
| **Generic Error Handling** | Hard to debug issues | 🟡 MEDIUM |

### 📈 **Why Refactor**

The current architecture makes it **impossible** to:
- Write unit tests without real API calls
- Add new filters without modifying existing code
- Mock external dependencies
- Extend functionality safely
- Maintain code quality as it grows

**Result:** Technical debt is accumulating, and future changes become increasingly risky.
