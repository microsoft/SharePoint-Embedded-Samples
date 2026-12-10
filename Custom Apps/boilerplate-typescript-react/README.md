# Boilerplate TypeScript React + Azure Functions

A reference boilerplate for building SharePoint Embedded applications using TypeScript, React, and Azure Functions. This is the TypeScript equivalent of the [boilerplate-react-azurefunction](../boilerplate-react-azurefunction) sample.

## Structure

| Folder | Description |
|--------|-------------|
| `react-client/` | React frontend (TypeScript) |
| `function-api/` | Azure Functions backend (TypeScript) |
| `common/` | Shared types and utilities |

## Setup

See [SETUP-CHECKLIST.md](./SETUP-CHECKLIST.md) for step-by-step instructions to get the app running locally.

## Quick Start

```bash
npm install
npm run start
```

Requires Node.js v22 LTS and Azure Functions Core Tools v4. The React client uses Vite (migrated from Create React App); `npm run start` launches the Vite dev server and `npm run build-cre` / `npm run preview-cre` build and preview the production bundle.

## Updating existing copies

The backend requires Axios 1.22.0 or later within major version 1 for security fixes.
After bringing these dependency changes into an existing copy, reinstall and build
the backend from the sample root:

```bash
cd function-api
npm ci
npm run build
```

Rebuild and redeploy any previously deployed backend to include the updated dependency.
