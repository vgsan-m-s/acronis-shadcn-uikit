# Used commands

## Initial setup
npm install -g pnpm --registry https://registry.npmjs.org/

## pnpm install
npm_config_registry=https://registry.npmjs.org/ pnpm install
pnpm --v

## build
pnpm run build

## run dev
cd packages/demo
pnpm run dev

## lint
pnpm run lint          # check all packages
pnpm run lint:fix      # auto-fix all packages
pnpm run lint:ts       # TypeScript type errors only

## test
pnpm run test          # run all tests (no watch)

# packages/ui only
pnpm run test:ui       # vitest with UI
pnpm run test:coverage # with coverage report

## storybook (packages/ui)
cd packages/ui
pnpm run storybook                    # dev server on :6006
pnpm run storybook:build              # static build
pnpm run storybook:test:visual        # visual regression tests
pnpm run storybook:test:visual:update # update snapshots

## type check
pnpm run type-check    # check all packages

## watch mode (ui lib, for local dev)
cd packages/ui
pnpm run dev           # vite build --watch (rebuilds on change)

## preview demo build
cd packages/demo
pnpm run preview       # serve production build locally
