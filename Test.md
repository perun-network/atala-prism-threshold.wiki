[![Test Coverage](https://github.com/perun-network/atala-prism-threshold/blob/gh-pages/badges/jacoco.svg?raw=true)](https://perun-network.github.io/atala-prism-threshold/)
[![CI](https://github.com/perun-network/atala-prism-threshold/actions/workflows/ci_cd.yml/badge.svg)](https://github.com/perun-network/atala-prism-threshold/actions/workflows/ci_cd.yml)

## Coverage Standards:
   - Instruction coverage: **90%** or higher.
   - Branches coverage: **80%** or higher
   - Critical areas must be thoroughly covered.


## Testing Frameworks and Tools
- **Framework**: The project uses [JUnit 5](https://junit.org/junit5/) for unit and integration testing.
- **Build Tool Integration**: Tests are executed using Gradle's test task.

## Unit Tests and Integration Tests.
    - Test individual components (e.g., classes, functions) in isolation.
    - Validate interactions between components.
    - Located in `src/test/kotlin`.

## Running Tests
To execute tests locally:

- **Run all tests**:
    ```bash
    ./gradlew test
    ```
- **Run a specific test class:
    ```bash
    ./gradlew test --tests <class_name>
    ```
## Test Coverage Report
The project uses [JaCoCo](https://www.eclemma.org/jacoco/) to measure test coverage.

1. Generate Coverage Report: Run the following command to generate the coverage report:
    ```bash
    ./gradlew jacocoTestReport
    ```
2. View the Report: The HTML report is available at:
    ```bash
    build/reports/jacoco/test/html/index.html
    ```
   or online at 
[Test Report](https://perun-network.github.io/ecdsa-threshold/)
 

