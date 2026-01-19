# Basic MCP with Node.js

This project is a basic implementation of a Model Context Protocol (MCP) server using Node.js. It provides a simple starting point for building MCP-compliant services and experimenting with MCP-based workflows.

## Features

- Easy to extend and customize
- Standard project structure

## Prerequisites

- [npm](https://www.npmjs.com/) (comes with Node.js)

## Installation

Clone the repository and install dependencies:

```bash

git clone <your-repo-url>
cd basic-mcp-with-nodejs
npm install
```

# Usage

## Manual test with Postman

![Postman Screenshot](Screenshot.png)

## Manual test with Node

```
echo '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | node server.js
```

## Automated tests

To run the automated tests, use the following command:

```bash
npx @modelcontextprotocol/inspector node server.js
```
