# Playwright Project with Agentic AI

A modern end-to-end testing framework powered by Playwright and enhanced with Agentic AI capabilities through Model Context Protocol (MCP) servers.

## 🚀 Features

- **Playwright Testing**: Cross-browser E2E testing framework
- **Behavior-Driven Development**: Integrated with Playwright BDD for human-readable test specifications
- **Agentic AI Integration**: MCP servers for enhanced testing automation
- **TypeScript Support**: Full TypeScript configuration for type safety
- **Multi-Browser Testing**: Support for Chromium, Firefox, and WebKit

## 📦 Installation

This project comes pre-configured with all necessary dependencies. If setting up from scratch:

```bash
npm install
```

## ⚙️ Recent Setup Commands

The following commands were recently executed to initialize and configure the project:

### TypeScript Node.js Types Installation
```bash
npm i --save-dev @types/node
```
**What it did**: Installed Node.js type definitions to enable TypeScript support for Node.js globals like `process`, enabling proper type checking and IntelliSense for Node.js APIs in the Playwright configuration.

### Playwright Agents Initialization
```bash
npx playwright init-agents --loop=vscode
```
**What it accomplished**:
- **MCP Server Configuration**: Set up Model Context Protocol servers in `.vscode/mcp.json` for AI-enhanced testing
- **Agent Integration**: Configured Playwright agents for automated test generation and execution
- **VS Code Loop**: Enabled seamless integration with VS Code for real-time AI assistance during development
- **Enhanced Testing Workflow**: Added intelligent test planning, debugging, and code generation capabilities

## 🏗️ Project Structure

```
├── tests/E2E/           # End-to-end test files
│   └── example.spec.ts  # Sample test cases
├── specs/               # Test plans and specifications
├── playwright.config.ts # Playwright configuration
├── tsconfig.json        # TypeScript configuration
└── .vscode/mcp.json     # MCP server configurations
```

## 🤖 MCP Servers

This project is enhanced with the following Model Context Protocol servers:

### Playwright MCP Server
- **Purpose**: Provides Playwright-specific AI assistance
- **Command**: `npx @playwright/mcp@latest`
- **Capabilities**: Test generation, debugging, and Playwright API guidance

### Playwright Test MCP Server
- **Purpose**: Advanced test automation and planning
- **Command**: `npx playwright run-test-mcp-server`
- **Capabilities**: Test planning, execution, and result analysis

### GitHub Copilot MCP Server
- **Purpose**: AI-powered code assistance and suggestions
- **URL**: `https://api.githubcopilot.com/mcp/`
- **Capabilities**: Code completion, refactoring, and documentation

## 🧪 Running Tests

### Run all tests
```bash
npx playwright test
```

### Run tests in headed mode (visible browser)
```bash
npx playwright test --headed
```

### Run specific test file
```bash
npx playwright test tests/E2E/example.spec.ts
```

### Generate test report
```bash
npx playwright show-report
```

## 📋 Test Development

### Using Playwright BDD

This project supports Behavior-Driven Development with Playwright BDD. Create feature files in the `specs/` directory and corresponding step definitions.

Example feature file (`specs/example.feature`):
```gherkin
Feature: User authentication
  Scenario: User logs in successfully
    Given I am on the login page
    When I enter valid credentials
    Then I should be redirected to the dashboard
```

### MCP Server Integration

The configured MCP servers provide AI assistance for:
- **Test Generation**: Automatically generate test cases from requirements
- **Test Planning**: Create comprehensive test plans
- **Debugging**: AI-powered test failure analysis
- **Code Assistance**: Intelligent code suggestions and completions

## 🔧 Configuration

### Playwright Configuration (`playwright.config.ts`)
- **Test Directory**: `./tests/E2E`
- **Browsers**: Chromium, Firefox, WebKit
- **Parallel Execution**: Enabled for faster test runs
- **Tracing**: Automatic trace collection on test failures

### TypeScript Configuration (`tsconfig.json`)
- **Target**: ES2020
- **Module**: CommonJS
- **Types**: Node.js type definitions included
- **Strict Mode**: Enabled for better code quality

## 🚀 CI/CD Integration

This setup is ready for CI/CD pipelines. The configuration includes:
- Parallel test execution
- Automatic retries on CI
- HTML test reports
- Trace collection for debugging

Example GitHub Actions workflow:
```yaml
name: E2E Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npx playwright install
      - run: npx playwright test
```

## 📚 Additional Resources

- [Playwright Documentation](https://playwright.dev/)
- [Playwright BDD](https://vitalets.github.io/playwright-bdd/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

## 🤝 Contributing

1. Create test plans in the `specs/` directory
2. Implement tests in `tests/E2E/`
3. Use MCP servers for AI-assisted development
4. Run tests before committing
5. Follow TypeScript best practices

## 📄 License

This project is licensed under the MIT License.