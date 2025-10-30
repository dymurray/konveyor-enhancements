---
title: CI Testing High Level Overview - Comprehensive Redesign
authors:
  - "@dymurray"
reviewers:
  - djzager
  - aufi
  - jortel
approvers:
  - djzager
  - aufi
  - jortel
creation-date: 2023-02-08
last-updated: 2025-10-29
status: implementable
see-also:
  - "/enhancements/tackle/testing/testing-responsibilities.md"
  - "/enhancements/tackle/testing/ci-shared-tests.md"
---

# Konveyor Testing Initiative

## Executive Summary

The Konveyor CI testing system requires significant improvements to address critical issues impacting development velocity and quality assurance. This enhancement proposes a shift from a monolithic CI system to a decoupled, component-level testing architecture with proper test tiering, standardized execution, and comprehensive validation of our core functionality - particularly Java source code analysis.

### Current Problems

The existing CI system has the following documented critical issues:

1. **Monolithic Architecture**: CI system is a large monolith used across all repositories, causing:
   - All code merging blocked when CI fails
   - Difficult to debug component-specific failures
   - No isolation between component tests

2. **Test Inconsistency**:
   - Different test sets for pre-release vs release builds
   - 15+ failures common in release builds due to minor UI changes
   - Inconsistent invocation methods across repositories
   - Multiple installation scripts with different behaviors
   - Stale images in API test triggers

3. **Inadequate Coverage**:
   - Analysis results have never been fully validated
   - CLI tests not used in PR regression testing
   - No nightly CLI test execution
   - UI test suite constantly fails with subset coverage
   - Component-level testing nearly non-existent

4. **Tool-Specific Issues**:
   - API tests add unnecessary abstraction layers
   - Cypress consumes excessive memory
   - Constant downstream failure chase
   - Difficult to contribute when new rules are added


## Release Signoff Checklist

- [x] Enhancement is `implementable`
- [x] Design details are appropriately documented from clear requirements
- [x] Test plan is defined
- [ ] User-facing documentation is created

## Motivation

The current CI system is hindering development velocity and product quality. With all repositories dependent on a single CI system, a failure in any component blocks all development across the entire Konveyor ecosystem. The lack of proper component isolation, inconsistent test execution, and absence of true analysis validation creates a fragile system where:

- Developers cannot merge code when unrelated components fail
- Team constantly chases release-build failures (15+ per release)
- Critical functionality (Java analysis) lacks proper verification
- New contributors struggle to add tests
- Component-level testing is rudimentary 

### Goals

* **Decouple CI Architecture**: Improve independent component testing and development
* **Standardize Test Execution**: Consistent invocation of integration tests and reporting across all repos
* **Validate Core Functionality**: Comprehensive analysis accuracy testing of the entire ruleset
* **Enable Progressive Testing**: Clear unit → integration → E2E test progression
* **Improve Developer Experience**: Easy local execution and debugging
* **Support Parallel Development**: Teams work independently without blocking others and breaking the project
* **Establish Test Ownership**: Clear responsibilities per component
* **Create Reusable Infrastructure**: Shared workflows and test utilities
* **Define Release Testing Strategy**: Clear test tiers for PRs, merges, nightly, and releases

### Non-Goals

* Replacing all existing test frameworks immediately
* Mandating specific test frameworks

## Proposal

### Testing Architecture Principles

The CI architecture will be built on these foundational principles:

1. **Component Independence**: Each component owns and executes its tests independently
2. **Progressive Validation**: Unit → Integration → E2E testing with clear boundaries
3. **Fail Fast**: Problems detected at the lowest possible level
4. **Reproducible Locally**: All tests executable on developer machines
5. **Standardized Patterns**: Consistent test patterns per language/framework
6. **Shared Infrastructure**: Reusable workflows and utilities in konveyor/ci
7. **Clear Ownership**: Defined responsibilities for test maintenance

### Component-Level Testing Strategy

Each Konveyor component will implement a multi-tier testing strategy:

#### Core Components Testing Requirements

**1. konveyor/java-analyzer-bundle**
- **Unit Tests**: JUnit tests for individual rule implementations
- **Integration Tests**: Test bundle integration with JDT.LS
- **Validation Tests**: Golden file comparison for analysis results
- **Performance Tests**: Benchmark rule execution time
- **Framework**: Maven/Tycho with JUnit 5

**2. konveyor/kantra**
- **Unit Tests**: Go table-driven tests for CLI commands
- **Integration Tests**: End-to-end scenario testing
- **Analysis Tests**: Validate analyzer invocation and results
- **Framework**: Go testing with testify, minimum 80% coverage

**3. konveyor/analyzer-lsp**
- **Unit Tests**: Provider interface testing
- **Integration Tests**: Language server protocol compliance
- **Rule Tests**: Rule execution validation
- **Framework**: Go testing with mockery for LSP mocking

**4. konveyor/tackle2-hub**
- **Unit Tests**: Repository and service layer tests
- **API Tests**: Full REST API coverage
- **Database Tests**: Migration and query validation
- **Framework**: Go table-driven tests with testcontainers

**5. konveyor/tackle2-ui**
- **Unit Tests**: Jest tests for components and utilities
- **Integration Tests**: Component interaction testing
- **E2E Tests**: Critical user journey validation
- **Visual Tests**: Screenshot comparison for UI consistency
- **Framework**: Jest + React Testing Library + Cypress

**6. konveyor/operator**
- **Unit Tests**: Controller logic validation
- **Integration Tests**: CR reconciliation testing
- **Upgrade Tests**: Operator upgrade scenarios
- **Framework**: Go with envtest for k8s API mocking

**7. konveyor/kai**
- **Unit Tests**: Python pytest for AI model interfaces
- **Integration Tests**: Model inference validation
- **Accuracy Tests**: Migration suggestion quality metrics
- **Framework**: Pytest with fixtures and parameterization

#### Test Suite Repositories

**konveyor/go-konveyor-tests**
- Focuses on API integration testing
- Consumes shared test cases from konveyor/ci
- Validates cross-component workflows

**konveyor/tackle-ui-tests**
- Comprehensive UI regression suite
- Reduced scope to critical paths only
- Uses mocked data for stability
- Memory-optimized Cypress configuration

**konveyor/kantra-cli-tests**
- CLI scenario testing
- Validates kantra against shared test cases
- Performance benchmarking

### Solutions to Current Problems

#### 1. Monolithic Architecture → Decoupled Components
**Problem**: Single CI failure blocks all development
**Solution**:
- Each repository maintains independent CI pipelines
- Component tests run in isolation
- Shared workflows from konveyor/ci for consistency
- Cross-component integration tests run separately

#### 2. Test Inconsistency → Standardized Execution
**Problem**: Different test sets and invocation methods
**Solution**:
- Single installation script in konveyor/ci
- Standardized test commands: `make test-unit`, `make test-integration`, `make test-e2e`
- Versioned test images with automatic updates
- Shared test cases for API/CLI/UI consistency

#### 3. Inadequate Coverage → Comprehensive Validation
**Problem**: Analysis results never validated, missing component tests
**Solution**:
- Golden file testing for all analysis outputs
- Mandatory component-level tests for PRs
- Nightly execution of all test suites
- Coverage requirements enforced (80% for Go, 70% for others)

#### 4. Tool-Specific Issues → Modern Testing Practices
**Problem**: Memory issues, abstraction layers, difficult contribution
**Solution**:
- Direct API testing without abstraction layers
- Cypress memory optimization with test splitting
- Test contribution templates and examples
- Automated test generation for new rules

### Testing Standards per Component Type
### TODO: Do we want to mandate specific frameworks or just patterns?

#### Go Components (hub, analyzer-lsp, kantra)
```go
// Standard test structure
func TestFeatureName(t *testing.T) {
    tests := []struct {
        name     string
        input    InputType
        expected OutputType
        wantErr  bool
    }{
        // Test cases
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // Test implementation
        })
    }
}
```
- Table-driven tests mandatory
- testify assertions for clarity
- testcontainers for database/service dependencies
- Minimum 80% code coverage

#### Java Components (java-analyzer-bundle)
```java
@Test
public void testRuleName() {
    // Given
    String sourceCode = loadTestFile("input.java");

    // When
    List<Violation> violations = analyzer.analyze(sourceCode);

    // Then
    assertThat(violations).hasSize(1);
    assertThat(violations.get(0).getRuleId()).isEqualTo("RULE_001");
}
```
- JUnit 5 with AssertJ
- Parameterized tests for rule variations
- Golden file testing for complex outputs
- Mutation testing with PITest

#### UI Components (tackle2-ui)
```typescript
describe('ComponentName', () => {
  it('should render correctly', () => {
    const { getByText } = render(<Component />);
    expect(getByText('Expected Text')).toBeInTheDocument();
  });

  it('should handle user interaction', async () => {
    const onClick = jest.fn();
    const { getByRole } = render(<Component onClick={onClick} />);

    await userEvent.click(getByRole('button'));
    expect(onClick).toHaveBeenCalledTimes(1);
  });
});
```
- Jest for unit tests
- React Testing Library for component tests
- Cypress for E2E with page object pattern
- Visual regression with Percy/Chromatic

#### Python Components (kai)
```python
@pytest.fixture
def model_fixture():
    return MockModel()

def test_inference(model_fixture):
    # Given
    input_data = load_test_data()

    # When
    result = model_fixture.infer(input_data)

    # Then
    assert result.confidence > 0.8
    assert result.suggestion in VALID_SUGGESTIONS
```
- Pytest with fixtures
- Parameterized testing for model variations
- Mock external services
- Performance benchmarking with pytest-benchmark


### CI/CD Pipeline Architecture

#### GitHub Actions Workflow Structure

Each repository will implement a standardized workflow structure:

```yaml
# .github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [main, release-*]
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        go: ['1.20', '1.21']
    steps:
      - uses: actions/checkout@v3
      - uses: konveyor/ci/.github/actions/setup@main
      - run: make test-unit
      - uses: codecov/codecov-action@v3

  integration-tests:
    needs: unit-tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: konveyor/ci/.github/actions/install-konveyor@main
      - run: make test-integration

  e2e-tests:
    if: github.event_name == 'push'
    needs: integration-tests
    uses: konveyor/ci/.github/workflows/e2e-suite.yml@main
    with:
      component: ${{ github.repository }}
```

#### Shared Workflows Repository (konveyor/ci)

The konveyor/ci repository will provide:

1. **Installation Scripts**:
   - `install-minikube.sh` - Consistent k8s setup
   - `install-konveyor.sh` - Single installation method
   - `setup-dependencies.sh` - Common tool installation

2. **Reusable Workflows**:
   - `component-test.yml` - Standard component testing
   - `e2e-suite.yml` - Cross-component E2E tests
   - `analysis-validation.yml` - Java analysis accuracy tests
   - `performance-benchmark.yml` - Performance regression detection

3. **Test Utilities**:
   - Test data fixtures
   - Mock service containers
   - Result comparison tools
   - Report generators

### Java Analysis Validation Framework

Given that Java source code analysis is Konveyor's primary use case, we need comprehensive validation:

#### 1. Golden File Testing
```yaml
# test-data/java-analysis/golden/
├── frameworks/
│   ├── spring-boot/
│   │   ├── input.java
│   │   ├── expected.yaml
│   │   └── dependencies.yaml
│   ├── jakarta-ee/
│   └── quarkus/
├── patterns/
│   ├── singleton/
│   ├── factory/
│   └── observer/
└── migrations/
    ├── javax-to-jakarta/
    ├── ejb-to-cdi/
    └── junit4-to-junit5/
```

Each test case includes:
- Source code input
- Expected violations/incidents
- Expected dependencies
- Performance baseline

#### 2. Rule Coverage Tracking
```go
type RuleCoverage struct {
    RuleID      string
    TestCases   []string
    Coverage    float64
    LastTested  time.Time
}

func ValidateRuleCoverage() error {
    for _, rule := range GetAllRules() {
        coverage := CalculateCoverage(rule)
        if coverage < MinRequiredCoverage {
            return fmt.Errorf("rule %s has insufficient coverage: %f", rule.ID, coverage)
        }
    }
    return nil
}
```

#### 3. Accuracy Metrics
- **Precision**: Correct violations / Total reported violations
- **Recall**: Found violations / Expected violations
- **F1 Score**: Harmonic mean of precision and recall
- **Performance**: Analysis time per KLOC

#### 4. Continuous Validation
- Nightly runs against real-world applications
- Comparison with previous versions
- Automated issue creation for regressions
- Performance trend tracking

## Design Details

### Test Tiering Strategy

Tests are organized into three tiers based on criticality:

**Tier 0 - Critical Path (5-10 minutes)**
- Basic smoke tests
- Core functionality validation
- Must pass for PR merge
- Examples:
  - Can create application via API
  - Can run basic Java analysis
  - UI loads without errors

**Tier 1 - Standard Features (30-45 minutes)**
- Full feature validation
- Integration scenarios
- Run on merge to main
- Examples:
  - Complete CRUD operations
  - Analysis with dependencies
  - Multi-language support

**Tier 2 - Extended Validation (2-3 hours)**
- Performance testing
- Stress testing
- Experimental features
- Run nightly
- Examples:
  - Large codebase analysis
  - Concurrent user testing
  - Memory leak detection

### Test Data Management

#### Shared Test Applications
Located in `konveyor/ci/test-data/applications/`:
- `tackle-testapp-public` - Basic Java EE application
- `customers-tomcat` - Spring Boot application
- `move2kube-demo` - Multi-language application
- `pathfinder-app` - Quarkus application

#### Test Case Format
```yaml
# konveyor/ci/test-cases/analysis/basic-java.yaml
name: Basic Java Analysis
description: Validates core Java analysis functionality
application:
  source: tackle-testapp-public
  branch: main
targets:
  - konveyor.io/target=eap8
  - konveyor.io/target=cloud-readiness
expected:
  violations:
    mandatory: 5
    potential: 12
  dependencies:
    - groupId: javax.ejb
      artifactId: javax.ejb-api
  tags:
    - Java EE
    - EJB
performance:
  max_duration: 30s
  max_memory: 512Mi
```

## Implementation History

- 2023-02-08: Initial enhancement proposal created
- 2023-03-23: Original implementation plan defined
- 2025-10-29: Comprehensive redesign addressing critical issues


## Implementation Roadmap

### Phase 1: Foundation
**Goal**: Establish component-level testing and decouple from monolithic CI

**Deliverables**:
1. Standardized Makefile targets in all repos
2. Component-level unit test requirements
3. GitHub Actions workflows for each component
4. Shared workflows in konveyor/ci
5. Basic Java analysis validation suite

**Success Metrics**:
- All components have independent CI pipelines
- 80% code coverage for Go components
- Zero monolithic CI dependencies

### Phase 2: Integration Testing
**Goal**: Implement cross-component integration testing

**Deliverables**:
1. Integration test suites per component
2. Shared test data repository
3. Test fixture libraries
4. Automated dependency management
5. Contract testing between services

**Success Metrics**:
- All API endpoints have integration tests
- CLI commands validated against API
- UI tests run against real backend

### Phase 3: Analysis Validation
**Goal**: Comprehensive Java analysis accuracy validation

**Deliverables**:
1. Golden file test suite for all rule categories
2. Rule coverage tracking system
3. Performance benchmarking framework
4. Accuracy metrics dashboard
5. Automated regression detection

**Success Metrics**:
- 100% rule coverage with test cases
- F1 score > 0.95 for Java analysis
- Performance regression detection < 5%

### Phase 4: Full E2E Testing
**Goal**: Complete end-to-end testing with all components

**Deliverables**:
1. Full user journey test coverage
2. Multi-component scenario testing
3. Performance and stress testing
4. Chaos engineering tests
5. Security scanning integration

**Success Metrics**:
- All critical user journeys tested
- Low test flakiness

## Test Plan

### Execution Strategy

#### Pull Request Testing
- Tier 0 tests mandatory (5-10 minutes)
- Component unit tests
- Basic integration tests

#### Merge to Main
- Tier 0 + Tier 1 tests (30-45 minutes)
- Full integration suite
- Cross-component validation
- Performance baseline checks

#### Nightly Execution
- All tiers (2-3 hours)
- Extended scenarios
- Stress testing
- Security scanning

#### Release Validation
- Full regression suite
- Upgrade/downgrade testing
- Multi-version compatibility
- Performance benchmarks

### Monitoring and Reporting

1. **Test Dashboard** (konveyor/ci)
   - Real-time test status
   - Historical trends
   - Flakiness tracking
   - Coverage metrics

2. **Alerts**
   - Slack notifications for failures
   - GitHub issues for regressions

3. **Reports**
   - Weekly test summary
   - Coverage trends

## Alternatives

### Alternative Approaches Considered

### Previous Attempts

1. [Konveyor API Tests in Python](https://github.com/konveyor/tackle-api-tests)
   - Good starting point but lacks integration with components
   - Lost Hub API compatibility with no typed API client

2. [Konveyor API Tests in Venom](https://github.com/aufi/konveyor-ci-playground)
   - YAML approach simplified test definitions and should drive our current discussion

3. [Hub testing discussion](https://github.com/konveyor/tackle2-hub/discussions/241)
   - Valuable input for component level testing on the hub

## Infrastructure Needed

### Required Infrastructure

1. **GitHub Actions Runners**
   - Standard GitHub-hosted runners for most tests
   - Self-hosted runners for performance tests
   - ARM runners for multi-arch validation

2. **Test Environments**
   - Minikube for local k8s testing
   - Kind for lightweight CI testing
   - Enterprise flavor of Kubernetes for release validation

3. **Storage and Artifacts**
   - GitHub Packages for test images (or ttl.sh)
   - Artifact storage for test reports

4. **Monitoring Tools**
   - Codecov for coverage tracking

## Security and Risk Mitigation

### Security Considerations

1. **No sensitive data in tests**
   - All test data must be synthetic
   - Regular scanning for secrets

## Conclusion

This design of the Konveyor CI testing system addresses all identified critical issues while establishing a modern, scalable testing architecture. By transitioning from a monolithic CI system to decoupled component-level testing, we will:

1. **Unblock Development**: Teams can work independently without being blocked by unrelated failures
2. **Improve Quality**: Comprehensive validation, especially for Java analysis accuracy
3. **Reduce Maintenance**: Standardized patterns and shared infrastructure
4. **Enable Contribution**: Clear testing standards and easy-to-follow patterns
5. **Accelerate Delivery**: Faster feedback loops and parallel execution

### Key Success Factors

1. **Executive Sponsorship**: Leadership support for resource allocation
2. **Team Buy-in**: All teams adopting the new standards
3. **Gradual Migration**: Phased approach to minimize disruption
4. **Continuous Improvement**: Regular retrospectives and adjustments
5. **Documentation**: Comprehensive guides and examples

This redesign represents a critical investment in the Konveyor project's future, enabling sustainable growth and garnering confidence in our testing practices and release quality.
