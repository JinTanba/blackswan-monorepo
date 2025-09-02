# BlackSwan Monorepo

A comprehensive DeFi insurance protocol ecosystem combining smart contracts, AO process orchestration, and AI agents.

## Architecture

This monorepo contains four main components:

### 🏦 BlackSwan Contract (`blackswan_contract/`)
Core DeFi insurance protocol with:
- Pool-based capital management system
- ERC1155 Coverage Tokens (CT) and ERC20 LP tokens
- Dynamic pricing based on utilization (U) and scarcity (k)
- Risk-based capital (RBC) buffers
- Automated settlement and maturity handling

### 🔄 AO Process (`blackswan_ao_process/`)
Arweave AO-based workflow orchestration:
- Decentralized process execution
- Data-Item storage for full auditability  
- LLM and HTTP adapter integrations
- Stateless executor pattern

### 🤖 AI Agent (`blackswan_agent/`)
Intelligent agent infrastructure for:
- Automated protocol interactions
- Market analysis and decision making
- Cross-component coordination

### 🔌 MCP Server (`mcp_server/`)
Model Context Protocol server providing:
- Standardized AI model interfaces
- Multi-provider LLM access
- Context management and caching

## Getting Started

### Prerequisites
- Node.js 18+
- Bun (for AO processes)
- Foundry (for smart contracts)
- Docker (for builds)

### Installation

```bash
# Install all dependencies
npm run install:all

# Build all packages
npm run build

# Start development servers
npm run dev
```

### Component-specific commands

```bash
# Smart contracts
npm run contracts:build
npm run contracts:test
npm run contracts:deploy

# AO processes  
npm run ao:build
npm run ao:test

# AI agents
npm run agent:dev

# MCP servers
npm run mcp:dev
```

## Workspace Structure

```
├── blackswan_contract/          # Solidity smart contracts
├── blackswan_ao_process/        # AO workflow processes  
├── blackswan_agent/             # AI agent infrastructure
├── mcp_server/                  # MCP protocol servers
├── packages/                    # Shared packages (future)
├── apps/                        # Applications (future)
├── package.json                 # Root package.json with workspaces
└── turbo.json                   # Turborepo configuration
```

## Development Workflow

1. **Local Development**: Use `npm run dev` to start all services
2. **Testing**: Run `npm test` for comprehensive testing
3. **Building**: Use `npm run build` for production builds
4. **Formatting**: Run `npm run format` to format all code

## Key Features

- 🔧 **Turborepo**: Fast, efficient monorepo builds and caching
- 📦 **Workspaces**: Shared dependencies and cross-package imports
- 🧪 **Testing**: Unified testing across all components
- 🎯 **TypeScript**: Strong typing throughout the ecosystem
- 🔍 **Linting**: Consistent code quality and formatting

## Contributing

1. Create feature branch from `main`
2. Make changes following existing patterns
3. Run tests: `npm test`
4. Format code: `npm run format` 
5. Submit PR with clear description

## License

MIT License - see individual component licenses for details.