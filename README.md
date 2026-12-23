# Veracode GitHub Workflow Tool Helper Functions

A GitHub Action that provides helper functions for integrating Veracode security scanning with GitHub workflows. This action processes Veracode scan results, creates GitHub check annotations, filters mitigated flaws, and validates Veracode API credentials.

## Overview

This action enables seamless integration between Veracode security scanning and GitHub workflows by:

- Processing pipeline scan and policy scan results
- Creating GitHub check annotations for security findings
- Filtering out mitigated vulnerabilities based on Veracode platform data
- Validating Veracode API credentials and policies
- Managing Veracode sandboxes and applications
- Registering builds and handling policy violations

Designed to work with the Veracode Workflow App and standalone GitHub Actions workflows.

## Features

### Core Actions

- **preparePipelineResults** - Process pipeline scan results and create GitHub check annotations, with optional filtering of mitigated findings
- **preparePolicyResults** - Process policy scan results with filtering based on mitigated flaws from the Veracode platform
- **getPolicyNameByProfileName** - Retrieve the policy name associated with a Veracode application profile
- **validateVeracodeApiCreds** - Validate Veracode API credentials
- **validatePolicyName** - Validate a policy name against specified criteria
- **validateIACPolicyName** - Validate an Infrastructure-as-Code (IaC) policy name
- **registerBuild** - Register a new build in Veracode
- **removeSandbox** - Remove a sandbox from a Veracode application
- **trim-sandboxes** - Trim sandboxes from an application profile to maintain a specified maximum count

### Filtering Options

The action supports multiple pipeline scan flaw filtering strategies:

- `all_results` - Includes all pipeline scan findings, regardless of policy violations
- `policy_violations` - Includes only findings that violate the security policy (default)
- `unmitigated_results` - Excludes mitigated findings and includes all remaining findings
- `unmitigated_policy_violations` - Includes only unmitigated findings that violate policy
- `new_findings` - Includes net new findings introduced in the current commit
- `new_policy_violations` - Includes net new policy-violating findings from the current commit

### GitHub Check Annotations

The action creates check annotations on pull requests with:

- File paths and line numbers for each finding
- Severity levels (critical, high, medium, low)
- CWE identifiers and finding details
- Filtering to handle line number changes using configurable slop threshold

## Usage

### Basic Usage

```yaml
- uses: veracode/github-actions-integration-helper@main
  with:
    action: 'preparePipelineResults'
    vid: ${{ secrets.VERACODE_ID }}
    vkey: ${{ secrets.VERACODE_KEY }}
    appname: 'Your Application Name'
    token: ${{ secrets.GITHUB_TOKEN }}
    check_run_id: ${{ github.run_id }}
    source_repository: ${{ github.repository }}
    head_sha: ${{ github.sha }}
```

### Inputs

#### Required Inputs

| Input | Description |
|-------|-------------|
| `action` | Action to execute (see Actions section) |
| `vid` | Veracode API ID |
| `vkey` | Veracode API Key |
| `appname` | Veracode Application Name |

#### Optional Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `token` | GitHub token for creating/updating checks | - |
| `check_run_id` | GitHub Check Run ID | - |
| `source_repository` | Source repository in `owner/repo` format | - |
| `fail_checks_on_policy` | Fail checks if policy fails | - |
| `fail_checks_on_error` | Fail checks if there are build errors | - |
| `sandboxname` | Sandbox name for sandbox operations | - |
| `policyname` | Policy name for validation | - |
| `path` | File path for findings | - |
| `start_line` | Start line number for findings | - |
| `end_line` | End line number for findings | - |
| `break_build_invalid_policy` | Break build on invalid policy name | - |
| `filter_mitigated_flaws` | Filter pipeline scan results based on mitigated flaws (true) or all policy flaws (false) | - |
| `check_run_name` | Name for the check run | - |
| `head_sha` | Head SHA of the commit | - |
| `branch` | Head branch name | - |
| `event_type` | Event type (policy, pipeline, or sandbox scan) | - |
| `issue_trigger_flow` | Flag to identify if scan was invoked by issue comment | - |
| `workflow_app` | Is this action called from the Veracode Workflow App | `true` |
| `line_number_slop` | Line number tolerance for matching findings | `3` |
| `pipeline_scan_flaw_filter` | Pipeline scan flaw filter strategy | `policy_violations` |
| `filtered_results_file` | Path to output filtered results file | - |
| `gitRepositoryUrl` | Git repository URL | - |
| `trim_to_size` | Number of sandboxes to keep when trimming | - |
| `platformType` | Platform environment type (CLOUD for GitHub.com or ENTERPRISE for GHES) | `CLOUD` |

## Project Structure

```
src/
├── index.ts                 # Action entrypoint
├── main.ts                  # Main action router
├── inputs.ts                # Input parsing and validation
├── checks.ts                # GitHub checks helper
├── app-config.ts            # Application configuration
├── api/                     # Veracode API integration
│   ├── http-request.ts      # HTTP request utilities
│   └── veracode-hmac.ts     # Veracode HMAC authentication
├── namespaces/              # Type definitions
│   ├── Checks.ts            # GitHub checks types
│   ├── VeracodeApplication.ts
│   ├── VeracodePolicyResult.ts
│   └── VeracodePipelineResult.ts
└── services/                # Business logic
    ├── application-service.ts    # Veracode application operations
    ├── check-service.ts          # GitHub check management
    ├── findings-service.ts       # Findings retrieval
    ├── policy-service.ts         # Policy operations
    ├── policy-results-services.ts
    └── pipeline-results-service.ts
```

## Development

### Prerequisites

- Node.js 24+
- npm or pnpm
- TypeScript 5.3+

### Installation

```bash
npm install
```

### Scripts

| Command | Description |
|---------|-------------|
| `npm run build` | Compile TypeScript to JavaScript |
| `npm run pack` | Bundle with `@vercel/ncc` for distribution |
| `npm run check-types` | Type-check without emitting files |
| `npm run lint` | Run ESLint |
| `npm run prettier` | Format code with Prettier |
| `npm test` | Run unit tests |
| `npm run test:coverage` | Run tests with coverage report |

### Building for Distribution

The action is bundled using `@vercel/ncc` for distribution:

```bash
npm run pack
```

This creates a single `dist/index.js` file that includes all dependencies.

## Testing

Unit tests are located in the `test/unit/` directory and use Jest.

```bash
npm run test:unit
npm run test:coverage
```

## API Integration

The action integrates with two main APIs:

### Veracode API

- Authenticates using HMAC SHA-256 signing
- Endpoints include:
  - Application profile endpoints
  - Findings endpoints
  - Policy endpoints
  - Build registration

### GitHub API

- Uses Octokit REST client for GitHub interactions
- Creates and updates check runs
- Adds annotations to pull requests

## Error Handling

The action provides detailed error handling including:

- Validation of input parameters
- Veracode API error responses
- GitHub API failures
- Build failure scenarios based on policy violations and unmitigated findings

## Security

- Veracode credentials (ID and Key) are passed securely via secrets
- GitHub token is used for authenticated API calls
- All sensitive data is handled according to best practices

## Contributing

Contributions are welcome! Please ensure:

- Code is properly typed with TypeScript
- All tests pass: `npm test`
- Code is formatted: `npm run prettier`
- Linting passes: `npm run lint`

## License

MIT

## Author

Vincent Deng

## Support

For issues, questions, or contributions, please visit the [GitHub repository](https://github.com/veracode/github-actions-integration-helper).
