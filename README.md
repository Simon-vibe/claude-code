# Claude Code (CLI)

An advanced, developer-focused command-line interface for interacting with Claude. This project is a TypeScript-based CLI application featuring a robust query engine, extensive tool integration, and a sophisticated assistant state management system.

## 🚀 Features

- **Interactive CLI**: Built with React and Ink for a responsive, terminal-based user interface.
- **Robust Query Engine**: Handles multi-turn conversations, state persistence, and complex logic.
- **Comprehensive Tool Set**: Integrated tools for filesystem operations, shell execution, web search, and more.
- **Cost & Usage Tracking**: Monitoring and reporting for API usage and associated costs.
- **Extensible Architecture**: Structured for easy integration of new tools and services.

## 📁 Project Structure

- `src/QueryEngine.ts`: The core conversational engine managing the lifecycle of interactions.
- `src/cli/`: Logic for the command-line interface and user interaction.
- `src/tools/`: Implementations of various tools that Claude can utilize.
- `src/services/`: API communication, usage logging, and external service integrations.
- `src/utils/`: Shared utilities for state management, configuration, and environment handling.

## 🛠️ Getting Started

### Prerequisites

- [Bun](https://bun.sh/) (The project appears to use Bun features) or Node.js.
- An Anthropic API Key.

### Installation

*Note: Since no `package.json` was present in the initial source, you may need to initialize the project dependencies.*

```bash
# Example if using bun
bun install
```

## 📜 Usage

Run the main entry point (typically `src/main.tsx`) using your preferred TypeScript runner.

```bash
bun src/main.tsx
```

## 🤝 Contributing

Contributions are welcome! Please ensure you maintain the existing code style and include tests for any new features.

## 📄 License

This project is licensed under the terms of the license included in the repository.
