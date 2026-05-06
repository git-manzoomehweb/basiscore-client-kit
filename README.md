# BasisCore Client Kit

This repository is a learning and coding reference for **BasisCore Client v2.39.6**.

The goal of this kit is to help developers and AI assistants learn, understand, and generate correct BasisCore Client code.

## Purpose

This project provides:

- BasisCore Client documentation
- JSONL training/example files
- Runtime files for local testing
- Mock backend tools for demos
- Runnable HTML examples
- Project templates for new BasisCore pages

## Repository Structure

```txt
basiscore-client-kit/
├── README.md
├── AI-INSTRUCTIONS.md
├── LEARNING-PATH.md
│
├── docs/
│   └── client-docs/
│
├── examples-bank/
│   └── tune-jsonl/
│
├── runtime/
│   ├── basiscore-2.39.6.min.js
│   ├── BasisCore_Mock_1.js
│   └── BasisCore_Mock_1.md
│
├── runnable-examples/
│
└── project-templates/
```

## Main Parts

### 1. `docs/client-docs`

This folder contains the main BasisCore Client documentation.

Use this folder as the **source of truth** for:

- BasisCore commands
- Attributes
- Host configuration
- Binding syntax
- Run modes
- API command
- DBSource command
- Print command
- Callback command
- Schema
- Forms
- Components
- Triggers
- Source propagation

### 2. `examples-bank/tune-jsonl`

This folder contains JSONL example files.

Each `.jsonl` file contains training examples.

Each line usually includes:

- a user request
- an assistant answer
- a complete or partial BasisCore code example

These files are used as an **example bank**.

They are not runtime files and should not be loaded directly in the browser.

Use them to find similar coding patterns and examples.

### 3. `runtime`

This folder contains files required for local demos and testing.

Important files:

- `basiscore-2.39.6.min.js`
  - The actual BasisCore Client runtime file.

- `BasisCore_Mock_1.js`
  - A JavaScript mock backend for local demos and training.
  - It intercepts `fetch` requests and returns mock BasisCore-shaped responses.

- `BasisCore_Mock_1.md`
  - Documentation for the mock layer.

### 4. `runnable-examples`

This folder contains complete runnable HTML examples.

These examples are useful for:

- learning BasisCore step by step
- testing commands locally
- understanding real usage patterns
- showing BasisCore behavior to new developers

### 5. `project-templates`

This folder contains starter templates for new BasisCore pages.

Use these when starting a new page or feature.

## Source Priority

When using this repository:

1. `docs/client-docs` is the main source of truth.
2. `examples-bank/tune-jsonl` is the example bank.
3. `runtime/BasisCore_Mock_1.js` is only for local demos and testing.
4. If documentation and examples conflict, follow the documentation.

## Important Concepts

Real BasisCore commands are HTML tags like:

```html
<basis core="api">
<basis core="dbsource">
<basis core="print">
<basis core="callback">
<basis core="component">
```

Mock helpers are JavaScript functions like:

```js
BasisCoreMock.route()
BasisCoreMock.bc.api()
BasisCoreMock.bc.apiMulti()
BasisCoreMock.bcResource()
```

Mock helpers are **not** BasisCore commands.

They are only used to simulate backend responses in local demos.

## Production Rule

Do not use `BasisCore_Mock_1.js` in production.

For production:

- remove mock scripts
- remove mock route definitions
- connect BasisCore commands to real backend endpoints
- make sure backend responses follow the BasisCore response shape

## How To Use This Kit With AI

When giving this repository to an AI assistant, say:

```txt
This repository is my BasisCore Client v2.39.6 reference.

Use:
- docs/client-docs as the main documentation
- examples-bank/tune-jsonl as the example bank
- runtime only for local demo/testing

Before generating code:
1. Read the relevant docs.
2. Search for similar examples in tune-jsonl.
3. Generate new code based on the docs and examples.
4. Clearly separate production BasisCore code from mock/demo code.
```

## Recommended Learning Order

1. Understand the basic idea of BasisCore Client.
2. Learn `core="print"`.
3. Learn `core="api"`.
4. Learn `core="dbsource"`.
5. Learn host configuration.
6. Learn callbacks and triggers.
7. Learn forms, schema, components, and advanced features.
8. Run the examples.
9. Build a real page.
