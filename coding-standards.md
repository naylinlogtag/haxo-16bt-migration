# Cimsense UI coding standards for HAXO agents

Applies to new and modified HAXO-16BT code in `cimsense-cloud-ui`. Read the target repo's instructions and the assigned task first. Use the existing toolchain and architecture. Keep changes, commits, and test evidence local as described in [the migration workflow](workflow.md).

## TypeScript and React

- Use `.ts` for logic and `.tsx` for JSX. Keep strict typing. Type props, API contracts, protocol data, errors and public boundaries. Use `unknown` and narrow input from BLE, files, storage and APIs before using it. Avoid new `any`, unchecked casts, and non-null assertions that hide missing data.
- Follow `eslint.config.mjs`. Use two-space indentation, single quotes in JS and TS, double quotes in JSX attributes, trailing commas in multiline lists and objects, and the existing import sort rules. Use `@/` for cross-folder imports. Match nearby conventions for details the linter leaves open.
- Use functional components and call Hooks at the top level. Keep render pure. Start user-triggered operations in event handlers and use Effects to subscribe or synchronize with external systems. Include dependencies and clean up subscriptions or timers when the Effect ends. Derive display values from existing state when possible.
- Name components and types with PascalCase and Hooks with a `use` prefix. Use named exports for reusable modules where it fits nearby code. Use the default export for Expo Router routes. Keep changes focused and preserve existing callers.

## Project structure and state

| Code | Place and pattern |
| --- | --- |
| Routes, layouts and route parameters | `src/app/`. Keep new route files thin. Validate route parameters and reuse the existing auth and permission gates. |
| Screen and feature UI | `src/screens/` and `src/components/`. Reuse shared controls, branding/theme tokens and nearby NativeWind or React Native styles. Give interactive controls accessible labels, roles and states where needed. |
| Feature orchestration | `src/hooks/` or the existing feature module. Keep screen state local. Use an existing Zustand store pattern when state must span screens. |
| Cloud requests and cache | `src/api/`. Reuse the existing authenticated API client, TanStack Query, and `QueryKeys` where applicable. Follow the existing account/team scoping and cache invalidation patterns. Import Zod through `@/lib/zod` when using it. |
| HAXO BLE and decoding | Keep HAXO transport and protocol code together under `src/api/` where it fits the existing BLE clients. Keep byte parsing independent of React, navigation and native modules so fixtures and physical BLE use the same decoder. |
| UI text | Use the existing i18next helpers and resource key structure under `src/i18n/`. Translate permission, error, Retry and empty-state text where it is displayed. For new English keys, check the UI/API catalog requirement and record any companion work locally. |
| Tests | Put new Jest tests beside the owning module or in its `__tests__` folder outside `src/app/`. Route tests can live under a screen or test directory and import the route. |

## HAXO UI parity

Use the matching LogTag Link screens as the reference for the in-scope user flow, information hierarchy, controls, and loading, empty, error and retry states. Preserve what users can see and do unless the task documents an approved difference. Do not copy the legacy visual styling pixel for pixel.

Build the screens with Cimsense Cloud UI's shared components and design patterns. Use its theme colors, fonts and typography, spacing, icons and navigation. During planning, identify the matching Link screens and the Cimsense components to reuse. During review, compare the resulting flow with Link and note intentional differences in the task handoff.

## Native BLE and web

- Reuse `src/api/ble/bleManager.ts` and `adapterReady.ts`. Keep native BLE initialization behind the native path. Use the existing lazy accessor and a platform guard or matching native/web modules outside the route tree. Keep web startup and existing Wi-Fi and Fusion onboarding working.
- Use the pinned DeviceSimulatorV2 package in [Local HAXO references](README.md#local-haxo-references) for app and protocol tests that do not require physical BLE. Run its HAXO mode over loopback in an iOS Simulator development build with the supplied adapter. Use fixtures to inject failures that the package does not expose. Keep synthetic devices local. Use native development builds on a physical Android phone and iPhone for BLE advertisements, permissions, GATT, negotiated MTU and radio behavior.
- Give each BLE operation a clear owner and bounded timeout. Serialize commands that share a session when replies could be confused. Clean up scan, notification and disconnect listeners on success, cancellation and failure. Discard stale replies and partial trips. Return typed outcomes that let the UI distinguish Bluetooth off, permission denied, timeout, disconnect and unsupported hardware.
- Keep wire units, timestamps and device identity explicit. Check frame lengths, checksums and page completeness before marking a trip complete. For logger writes, follow the task's read-back and retry requirements. Keep credentials and session tokens out of logs and evidence. Use the pinned firmware as the wire-protocol reference and the Link Bluetooth byte map for LTD output. Both are linked in [Local HAXO references](README.md#local-haxo-references).

## Verification before local review

Use the target repo's npm scripts. Match the CI Node.js version, currently Node 20. Install locked dependencies with `npm ci --include=optional` when the task worktree needs them.

```sh
npm run lint
npm run type-check
npm test -- --runInBand
git diff --check
```

Run focused Jest tests during implementation. Add or update regression coverage for changed behavior, including malformed or incomplete data and cleanup where relevant. Use `npm run web:build` when route changes or native imports can affect the web bundle. Verify browser startup when the task requires it. Run and record the Android/iOS smoke checks for native BLE changes using the task's hardware checklist.

Use the non-fixing checks above for review. The repo's `npm run validate` starts with `lint:fix` and can edit working files. Keep formatting changes scoped. Report baseline failures separately and avoid expanding the lint suppression baseline for new code. Record each executed command, its result, and any unrun or blocked check in the task.

## Checkout review

Reviewed local `main` at `7b811d97b`. The checkout declares Expo SDK 54, React 19.1, React Native 0.81.5 and Expo Router 6. This was a source and configuration review. The inspected checkout had no `node_modules/.bin`, so lint, type-check, tests and builds were not run.

| Area | What the checkout shows |
| --- | --- |
| TypeScript and Router | Strict TypeScript extends `expo/tsconfig.base` and maps `@/` to `src/`. Expo Router uses `src/app/` with typed routes enabled. The Drive file route is a good example of a thin route with permission handling and parameter validation. |
| ESLint and style | Expo flat config, TypeScript rules, React Compiler checks, import sorting and custom i18n rules are enabled. The tracked suppression file records 18 i18n suppressions across seven files. No tracked Prettier config or repository-wide coding guide was found in this checkout. Keep the current ESLint style. |
| Tests and CI | Jest uses the `jest-expo` preset and the repo has React Native Testing Library. The PR workflow runs lint, TypeScript, Jest and a web export. Some existing tests are under `src/app/`. Metro excludes `.test` and `.spec` files. For new tests, follow Expo's recommendation to place them outside the route directory. |
| Feature boundaries | Existing code includes thin routes, shared state and API hooks, alongside larger routes such as Fusion Connect. Use the thin-route example for new HAXO work. |
| Cross-platform BLE | The shared BLE accessor loads the native module lazily. The adapter helper distinguishes hardware and permission states and cleans up its subscription. These are useful patterns for HAXO. |

Repository evidence — `tsconfig.json`, `eslint.config.mjs`, `eslint-suppressions.json`, `package.json`, `app.config.js`, `metro.config.js`, `.github/workflows/pr_build_test.yml`, and `.github/workflows/i18n_catalog_drift.yml`.

## References

- [Expo TypeScript](https://docs.expo.dev/guides/typescript/) and [Expo ESLint](https://docs.expo.dev/guides/using-eslint/)
- [React Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks), [render purity](https://react.dev/reference/rules/components-and-hooks-must-be-pure), and [Effect lifecycle](https://react.dev/learn/lifecycle-of-reactive-effects)
- [Expo platform-specific modules](https://docs.expo.dev/router/advanced/platform-specific-modules/) and [development builds](https://docs.expo.dev/develop/development-builds/faq/)
- [Expo Jest testing](https://docs.expo.dev/develop/unit-testing/) and [Expo Router testing](https://docs.expo.dev/router/reference/testing/)
