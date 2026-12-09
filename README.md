# LeanFT Java E2E Tests

An example UI automation project using Java, Cucumber, JUnit, and the HPE LeanFT SDK (now part of UFT Developer).

## Requirements

- Java and Maven
- A compatible HPE LeanFT/UFT Developer installation and runtime
- The application under test and browser environment configured locally

## Run

After configuring the LeanFT dependencies and runtime, run from the repository root:

```bash
mvn test
```

The project also includes a Cucumber feature for a shopping workflow. The LeanFT SDK dependencies may need to be installed or configured in the local Maven environment.
