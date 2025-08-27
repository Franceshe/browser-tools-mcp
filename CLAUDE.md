# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

BrowserTools MCP is a browser monitoring and interaction tool that enables AI applications to capture and analyze browser data through a Chrome extension via the Model Context Protocol (MCP). The project consists of three main components that work together to provide comprehensive browser automation and audit capabilities.

## Commands

### Development Commands

**MCP Server (browser-tools-mcp):**
```bash
cd browser-tools-mcp
npm run build          # Build TypeScript to JavaScript
npm run start          # Build and start the MCP server
npm run inspect        # Run with MCP inspector for debugging
npm run inspect-live   # Live inspect with the published package
npm run update         # Build, bump version, and publish
```

**Browser Tools Server (browser-tools-server):**
```bash
cd browser-tools-server  
npm run build           # Build TypeScript to JavaScript
npm run start           # Build and start the browser connector server
```

### Installation & Setup Commands

**Install Chrome Extension:**
Download from: https://github.com/AgentDeskAI/browser-tools-mcp/releases/download/v1.2.0/BrowserTools-1.2.0-extension.zip

**Install MCP Server (for IDE integration):**
```bash
npx @agentdeskai/browser-tools-mcp@latest
```

**Run Browser Tools Server (middleware):**
```bash
npx @agentdeskai/browser-tools-server@latest
```

### Testing Commands

Since there are no formal test scripts, testing should be done by:
1. Starting both servers
2. Installing the Chrome extension
3. Opening DevTools → BrowserToolsMCP panel
4. Testing the MCP tools through an IDE like Cursor

## Architecture

### Three-Component System

```
┌─────────────┐     ┌──────────────┐     ┌───────────────┐     ┌─────────────┐
│  MCP Client │ ──► │  MCP Server  │ ──► │  Node Server  │ ──► │   Chrome    │
│  (e.g.      │ ◄── │  (Protocol   │ ◄── │ (Middleware)  │ ◄── │  Extension  │
│   Cursor)   │     │   Handler)   │     │               │     │             │
└─────────────┘     └──────────────┘     └───────────────┘     └─────────────┘
```

**1. Chrome Extension (`chrome-extension/`):**
- Captures browser logs, network requests, and screenshots
- Monitors DOM elements and user interactions
- Communicates with Node server via WebSocket
- Located in Chrome DevTools panel

**2. Browser Tools Server (`browser-tools-server/`):**
- Node.js middleware server (browser-connector.ts)
- Manages WebSocket connections to Chrome extension
- Handles screenshot capture and file operations
- Runs Lighthouse audits via Puppeteer
- Exposes HTTP endpoints for data retrieval

**3. MCP Server (`browser-tools-mcp/`):**
- Implements Model Context Protocol interface
- Translates MCP tool calls to browser server requests
- Provides standardized API for AI clients
- Auto-discovers browser server connection

### Key Architecture Components

**Server Discovery System:**
- MCP server automatically discovers browser connector server
- Tests multiple host/port combinations (localhost:3025-3035)
- Validates server identity via `.identity` endpoint
- Implements reconnection logic for fault tolerance

**Lighthouse Integration:**
- Uses headless Chrome/Edge for web audits
- Supports accessibility, performance, SEO, and best practices audits
- Manages browser lifecycle with cleanup scheduling
- Configurable resource blocking for different audit types

**Data Processing:**
- Intelligent log truncation based on token limits
- Automatic header filtering for security
- Configurable string size limits
- Request/response header visibility controls

## Key Files & Their Purposes

**MCP Server (`browser-tools-mcp/`):**
- `mcp-server.ts`: Main MCP protocol implementation, defines all available tools
- `package.json`: MCP server package configuration and CLI binary

**Browser Tools Server (`browser-tools-server/`):**
- `browser-connector.ts`: Core middleware server with WebSocket handling
- `puppeteer-service.ts`: Headless browser management for audits
- `lighthouse/index.ts`: Lighthouse audit orchestration
- `lighthouse/accessibility.ts`: WCAG compliance audits
- `lighthouse/performance.ts`: Page speed and loading audits
- `lighthouse/seo.ts`: Search engine optimization audits
- `lighthouse/best-practices.ts`: Web development best practices
- `lighthouse/types.ts`: TypeScript definitions for audit system

**Chrome Extension (`chrome-extension/`):**
- `background.js`: Extension background script
- `panel.js`: DevTools panel implementation
- `devtools.js`: DevTools integration
- `manifest.json`: Extension configuration

## Available MCP Tools

When the system is running, these tools are available to AI clients:

**Browser Data Tools:**
- `getConsoleLogs`: Retrieve browser console logs
- `getConsoleErrors`: Get console error messages
- `getNetworkLogs`: Fetch successful network requests
- `getNetworkErrors`: Get failed network requests
- `getSelectedElement`: Get currently selected DOM element
- `wipeLogs`: Clear all stored logs from memory
- `takeScreenshot`: Capture screenshot of current tab

**Audit Tools:**
- `runAccessibilityAudit`: WCAG compliance analysis
- `runPerformanceAudit`: Page loading and speed analysis  
- `runSEOAudit`: Search engine optimization analysis
- `runBestPracticesAudit`: Web development best practices
- `runNextJSAudit`: Next.js specific SEO recommendations (prompt-based)

**Workflow Tools:**
- `runAuditMode`: Execute all audit tools in sequence
- `runDebuggerMode`: Systematic debugging workflow with logging guidance

## Environment Configuration

**Port Configuration:**
- Default port: 3025
- Environment variable: `BROWSER_TOOLS_PORT`
- Auto-discovery range: 3025-3035
- Host binding: `SERVER_HOST` (default: 0.0.0.0)

**Path Configuration:**
- Screenshot path: `~/Downloads/mcp-screenshots` (configurable)
- Cross-platform path normalization (Windows/WSL/macOS/Linux)

**Settings Configuration:**
- Log limits, token limits, header visibility
- Model selection, string truncation
- Screenshot folder path and auto-paste settings

## Development Notes

**TypeScript Configuration:**
- Both servers use TypeScript with separate tsconfig.json files
- ES modules enabled in browser-tools-server
- CommonJS modules in browser-tools-mcp for MCP compatibility

**Package Management:**
- Separate package.json for each component
- Browser-tools-server uses ES module imports (.js extensions required)
- MCP server uses Node.js style requires

**Error Handling:**
- Comprehensive server discovery with fallback mechanisms
- Graceful browser lifecycle management
- WebSocket connection resilience
- Lighthouse audit error recovery

**Security Considerations:**
- Header sanitization for sensitive data
- File path validation and normalization
- WebSocket connection validation
- Rate limiting and timeout handling

## Troubleshooting

**Connection Issues:**
1. Ensure Chrome extension is installed and active
2. Check that browser-tools-server is running
3. Verify no port conflicts (check ports 3025-3035)
4. Restart Chrome completely (not just close window)

**Audit Issues:**
1. Verify Chrome/Edge browser installation
2. Check URL is valid (not about:blank)
3. Ensure adequate system resources for headless browser
4. Review browser permissions for file system access

**Extension Issues:**
1. Open Chrome DevTools → BrowserToolsMCP panel
2. Check WebSocket connection status
3. Verify extension permissions
4. Clear extension data if needed