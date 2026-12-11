<div align="center">

# Easy React Native Starter

**A production-capable Expo foundation for maintainable cross-platform Android, iOS, and web applications.**

[![Use this template](https://img.shields.io/badge/use%20this%20template-2EA44F?logo=github&logoColor=white)](https://github.com/FonijBuild/easy-react-native-starter/generate)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white) ![React Native](https://img.shields.io/badge/React%20Native-61DAFB?logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![pnpm](https://img.shields.io/badge/pnpm-F69220?logo=pnpm&logoColor=white)

[Contribute](https://github.com/FonijBuild/.github/blob/main/CONTRIBUTING.md) · [Discussions](https://github.com/orgs/FonijBuild/discussions) · [Issues](https://github.com/FonijBuild/easy-react-native-starter/issues)

</div>

> “What do we build for, if not to lessen each other’s hardship?”

## Best for

✅ Android and iOS products from one codebase

✅ Products that need native device capabilities

✅ Mobile-first products with authenticated flows

✅ Projects that may share a backend with web clients

**Not for:** Products whose only required surface is a conventional desktop-first website.

## Features

- Expo Router and typed navigation boundaries
- Authentication, onboarding, settings, and app-shell foundations
- Theme, i18n, LTR/RTL, storage, query, form, and validation layers
- Testing, build profiles, CI, and configuration conventions
- AI-agent rules, specs, and architecture documentation

## Quick start

**Using Fonij CLI (recommended):**

```bash
npx @fonijbuild/cli create my-product
```

**Using GitHub CLI:**

```bash
gh repo create my-product \
  --template FonijBuild/easy-react-native-starter \
  --private --clone

cd my-product
cp .env.example .env
pnpm install
pnpm check
pnpm dev
```
