# Contributing to ret-sync for Ghidra

We welcome contributions to the ret-sync Ghidra plugin! This document provides guidelines for contributing to the project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Process](#development-process)
- [Submitting Changes](#submitting-changes)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Documentation](#documentation)

## Code of Conduct

This project adheres to a code of conduct that we expect all contributors to follow. Please be respectful and professional in all interactions.

## Getting Started

### Prerequisites

- Java 21 or higher
- Ghidra 11.4.2 or later
- Git for version control
- Understanding of Ghidra plugin development

### Setting Up Development Environment

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd ret-sync-ghidra
   ```

2. **Set up Ghidra environment:**
   ```bash
   export GHIDRA_INSTALL_DIR=/path/to/ghidra
   ```

3. **Build the project:**
   ```bash
   ./gradlew buildExtension
   ```

4. **Install in Ghidra:**
   - Use the built extension from `dist/` directory
   - Follow installation instructions in [docs/INSTALL.md](docs/INSTALL.md)

## Development Process

### Branching Strategy

- **main**: Production-ready code
- **develop**: Integration branch for new features
- **feature/***: Individual feature branches
- **bugfix/***: Bug fix branches
- **hotfix/***: Critical fixes for production

### Workflow

1. **Create a feature branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes:**
   - Follow coding standards
   - Add tests if applicable
   - Update documentation

3. **Commit your changes:**
   ```bash
   git commit -m "Add: Brief description of changes"
   ```

4. **Push and create pull request:**
   ```bash
   git push origin feature/your-feature-name
   ```

## Submitting Changes

### Pull Request Process

1. **Ensure your PR:**
   - Has a clear title and description
   - References related issues
   - Includes tests for new functionality
   - Updates relevant documentation
   - Passes all existing tests

2. **PR Template:**
   ```markdown
   ## Description
   Brief description of changes

   ## Type of Change
   - [ ] Bug fix
   - [ ] New feature
   - [ ] Documentation update
   - [ ] Refactoring
   - [ ] Performance improvement

   ## Testing
   - [ ] Tests added/updated
   - [ ] Manual testing completed
   - [ ] All tests pass

   ## Documentation
   - [ ] Documentation updated
   - [ ] README updated if needed
   ```

### Commit Message Format

Use conventional commits format:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Test additions/changes
- `chore`: Build process or auxiliary tool changes

**Examples:**
```
feat(sync): Add support for breakpoint synchronization
fix(network): Resolve connection timeout issues
docs(api): Update protocol documentation
```

## Coding Standards

### Java Code Style

- **Indentation:** Use tabs (4 spaces)
- **Line length:** Maximum 100 characters
- **Naming conventions:**
  - Classes: PascalCase
  - Methods: camelCase
  - Constants: UPPER_SNAKE_CASE
  - Variables: camelCase

### Code Quality

- Write clear, self-documenting code
- Add JavaDoc comments for public methods and classes
- Follow existing code patterns in the project
- Handle exceptions appropriately
- Use meaningful variable and method names

### Example Code Style

```java
/**
 * Handles synchronization requests from connected debugger clients.
 */
public class RequestHandler {
    private static final int DEFAULT_TIMEOUT = 30;
    private final RetSyncPlugin plugin;
    
    /**
     * Processes a JSON synchronization request.
     * 
     * @param jsonRequest The JSON request string
     * @return true if processing was successful
     */
    public boolean processRequest(String jsonRequest) {
        // Implementation
    }
}
```

## Testing

### Test Categories

1. **Unit Tests:** Test individual components in isolation
2. **Integration Tests:** Test component interactions
3. **Manual Tests:** Test full workflow with actual debuggers

### Running Tests

```bash
# Run all tests
./gradlew test

# Run specific test class
./gradlew test --tests RequestHandlerTest

# Generate test reports
./gradlew test jacocoTestReport
```

### Writing Tests

- Place test files in `src/test/java/`
- Use JUnit 5 for unit tests
- Mock external dependencies
- Test both success and failure scenarios

## Documentation

### Documentation Standards

- Update relevant documentation for any changes
- Use clear, concise language
- Include code examples where appropriate
- Follow existing documentation structure

### Documentation Files

- **README.md**: Project overview and quick start
- **docs/**: Detailed documentation
  - **INSTALL.md**: Installation instructions
  - **USAGE.md**: Usage guide and examples
  - **API.md**: Technical API documentation
  - **CONFIGURATION.md**: Configuration reference
  - **TROUBLESHOOTING.md**: Problem resolution guide

### Documentation Updates Required For:

- New features or functionality
- Configuration changes
- API modifications
- New dependencies or requirements
- Bug fixes that affect user behavior

## Issue Reporting

### Bug Reports

Include the following information:

- **Environment:** OS, Ghidra version, Java version
- **Steps to reproduce:** Clear, numbered steps
- **Expected behavior:** What should happen
- **Actual behavior:** What actually happens
- **Logs/Screenshots:** Any relevant error messages or images
- **Configuration:** Relevant configuration files

### Feature Requests

Include the following information:

- **Use case:** Why is this feature needed?
- **Proposed solution:** How should it work?
- **Alternatives:** Other approaches considered
- **Additional context:** Any other relevant information

## Security

### Reporting Security Issues

- Do not report security vulnerabilities in public issues
- Contact maintainers privately for security concerns
- Provide detailed information about the vulnerability
- Allow time for fixes before public disclosure

## Release Process

### Version Management

- Follow semantic versioning (MAJOR.MINOR.PATCH)
- Update version in `extension.properties`
- Update `CHANGELOG.md` with release notes
- Tag releases in Git

### Release Checklist

- [ ] All tests pass
- [ ] Documentation updated
- [ ] Version numbers updated
- [ ] Changelog updated
- [ ] Extension built and tested
- [ ] Git tag created
- [ ] Release notes prepared

## Getting Help

### Support Channels

- **Documentation:** Check existing documentation first
- **Issues:** Search existing issues before creating new ones
- **Discussions:** Use discussions for questions and ideas
- **Contact:** Reach out to maintainers for complex issues

### Development Resources

- [Ghidra API Documentation](https://ghidra.re/ghidra_docs/api/)
- [Ghidra Extension Development](https://ghidra.re/courses/GhidraClass/Intermediate/ExtensionDevelopment.html)
- [ret-sync Main Project](https://github.com/bootleg/ret-sync)

## Recognition

Contributors will be acknowledged in:
- Project README
- Release notes
- Git commit history
- Special recognition for significant contributions

Thank you for contributing to ret-sync for Ghidra!
