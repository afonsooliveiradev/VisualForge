# VisualForge — Integration Examples

This directory contains examples demonstrating how to consume
`@visualforge/react` in React applications.

## Current status

VisualForge is in private alpha (`0.1.0-alpha.0`).
The package is not published to the public npm registry.

## External consumer

The `external-consumer` directory contains a standalone React,
TypeScript, and Vite application.

It demonstrates:

- Importing `KpiCard` and `BarChart`.
- Importing the `ChartDataPoint` TypeScript type.
- Reading `VISUALFORGE_VERSION`.
- Building an application that consumes the packaged library.

## Automated verification

From the repository root:

```bash
npm ci
npm run verify:external
```

The verification script:

1. Builds `@visualforge/react`.
2. Generates a local npm tarball using `npm pack`.
3. Creates an isolated temporary consumer.
4. Installs the consumer dependencies and packaged library.
5. Verifies JavaScript and TypeScript declaration files.
6. Builds the external React application.
7. Removes the temporary directory.

This validates local package consumption.
It does not publish the library to npm.

## Explore the gallery

```bash
npm run build -w @visualforge/react
npm run dev
```

Open the local URL displayed by Vite.

## Documentation

- [Component API](../docs/components.md)
- [React package](../packages/react/README.md)
- [Contributing](../CONTRIBUTING.md)

## Limitations

- The package is private and not available on the npm registry.
- The external example is intended for integration verification.
- Component APIs may change during the alpha phase.

---

**VisualForge — Build. Visualize. Reuse.**
