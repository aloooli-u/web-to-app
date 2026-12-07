# React Native / Expo
- Create with `npx create-expo-app`; re-implement screens as native components, reuse business logic/API clients/types from the web codebase via a shared package (monorepo: `packages/core`).
- Use `expo-notifications`, `expo-splash-screen`, `expo-secure-store`, `expo-linking`; `react-navigation` for routing.
- Offline: TanStack Query persistence + `expo-sqlite` or MMKV; NetInfo for a connectivity banner.
- `react-native-webview` can host non-core pages for a quick hybrid, but not the core screens.
- Builds: EAS Build (`eas build -p android|ios`) handles iOS without a local Mac.
