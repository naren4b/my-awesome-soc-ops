# Project Guidelines

## Build And Validate First
- Use Node.js 22+ (see README prerequisites).
- Install dependencies with npm install.
- Use npm run dev for local development.
- Before finishing any code change, run:
  - npm run lint
  - npm run build
  - npm run test

## Architecture
- App entry is src/main.tsx and top-level flow is in src/App.tsx.
- UI screens live in src/components.
- Stateful game orchestration lives in src/hooks/useBingoGame.ts.
- Core bingo rules stay in pure utilities in src/utils/bingoLogic.ts.
- Keep game-rule logic in utils and keep React hooks/components focused on UI and state wiring.

## Code Style And Patterns
- TypeScript is strict and noUnusedLocals/noUnusedParameters are enabled in tsconfig.app.json.
- Use functional React components and hooks.
- Prefer immutable updates for arrays/objects.
- Preserve SSR-safe guards for browser APIs (for example localStorage access patterns in src/hooks/useBingoGame.ts).

## Testing Conventions
- Unit and logic tests use Vitest + jsdom with setup in src/test/setup.ts.
- When changing bingo logic, update tests in src/utils/bingoLogic.test.ts in the same change.
- Keep behavior-driven test names and cover edge cases (rows, columns, diagonals, free-space behavior).

## Tailwind And Styling
- This repo uses Tailwind CSS v4 via @tailwindcss/vite plugin in vite.config.ts.
- Keep design tokens in @theme blocks in src/index.css.
- Do not introduce tailwind.config.js unless the project explicitly migrates to that approach.

## Deployment-Aware Development
- Vite base path is environment-aware in vite.config.ts using VITE_REPO_NAME for GitHub Pages.
- Avoid hardcoding root-relative asset paths that would break when deployed under /{repo}/game/.

## Reference Docs
- Project overview and run instructions: README.md
- Workshop flow: workshop/GUIDE.md
- Setup lab: workshop/01-setup.md
- Design lab: workshop/02-design.md
- Contribution policy: CONTRIBUTING.md
- Tailwind v4 repo instruction: .github/instructions/tailwind-4.instructions.md
