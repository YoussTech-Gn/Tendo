# Tendo

An Expo SDK 58 and React Native learning project that loads Pokémon data from PokéAPI. It uses Expo Router for navigation and Redux Toolkit for asynchronous data fetching and state.

## Run locally

```sh
npm ci
npm start
```

Open the project in a compatible Expo development environment. Internet access is required to load Pokémon data. The default endpoint can be overridden with `EXPO_PUBLIC_POKEMON_API` in a local environment file; Expo public environment variables are included in client builds and must not contain secrets.

Use an SDK 58-compatible Expo Go client or rebuild your development client after upgrading native dependencies.

## Checks

```sh
npm run lint
npx tsc --noEmit
npx expo-doctor
npx expo export --platform web
```

## Project structure

- `src/app/(pokemon)` contains the list and detail routes.
- `src/store/pokemon` contains data-fetching actions.
- `src/components` contains UI components.

This is a learning project; behavior and coverage may be incomplete.
