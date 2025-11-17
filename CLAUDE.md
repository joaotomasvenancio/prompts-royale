# CLAUDE.md - AI Assistant Guide for Prompts Royale

## Project Overview

**Prompts Royale** is a prompt engineering battle arena application that helps users iteratively improve prompts through competitive evaluation. It uses:
- **Monte Carlo matchmaking** to efficiently select which prompts to compare
- **ELO rating system** to rank prompt candidates
- **GPT models** to judge quality and generate variations
- **Client-side architecture** - all data stored in browser LocalStorage (privacy-first)

**Key Insight**: This is a local-first application with NO backend database. Everything runs in the browser and persists to LocalStorage.

---

## Tech Stack

### Core Framework
- **Nuxt 3** (v3.6.2) - Vue.js SSR/SSG meta-framework
- **Vue 3** - Frontend with Composition API
- **TypeScript** - All code is type-safe
- **Bun** - Runtime and package manager (NOT npm/yarn)

### Key Libraries
- **cursive-gpt** (v0.8.0) - OpenAI API wrapper (core dependency)
- **@nuxthq/ui** - UI component library (built on Headless UI)
- **UnoCSS** - Atomic CSS engine
- **VueUse** - Composition API utilities
- **ECharts + vue-echarts** - Rating visualization
- **p-limit** - Promise concurrency control
- **resguard** - Error handling wrapper
- **random-normal** - Normal distribution RNG for Monte Carlo

### Deployment
- **Cloudflare Workers** (configured via `wrangler.toml`)

---

## Directory Structure

```
prompts-royale/
├── components/           # Vue components (UI building blocks)
├── composables/         # Business logic & state (CORE LOGIC HERE)
├── pages/               # Route pages (index.vue, settings.vue)
├── layouts/             # Layout wrappers
├── utils/               # Pure utility functions & types
├── server/api/          # Server endpoints (minimal - just health check)
├── plugins/             # Nuxt plugins (client-only)
├── public/              # Static assets
├── .vscode/             # VSCode configuration
├── nuxt.config.ts       # Nuxt configuration
├── app.config.ts        # UI theme configuration
├── uno.config.ts        # UnoCSS configuration
├── wrangler.toml        # Cloudflare Workers config
└── package.json         # Dependencies (use `bun` not npm)
```

---

## Critical Files Reference

### Core Business Logic (READ THESE FIRST)
- **`composables/auto-prompter.ts`** - THE HEART OF THE APP
  - Contains all battle logic, matchmaking, scoring, ELO updates
  - Manages candidates, test cases, battles state
  - All AI operations (generation, judging, embeddings)

- **`utils/types.ts`** - TypeScript definitions
  - `Candidate`, `TestCase`, `Battle`, `RatingIteration`

- **`utils/synced-state.ts`** - State management pattern
  - Dual-sync between Vue reactive state + LocalStorage
  - Used throughout app for persistence

### Settings & Configuration
- **`composables/settings.ts`** - All app settings state
  - API keys, model selection, ELO parameters, temperatures

- **`composables/default-prompts.ts`** - System prompts
  - Default prompts for candidate generation and judging

### Main UI Components
- **`pages/index.vue`** - Main arena page
- **`pages/settings.vue`** - Settings page
- **`components/app-input-area.vue`** - Task description & test cases
- **`components/app-candidate-list.vue`** - Ranked prompt list
- **`components/app-battle-list.vue`** - Battle history
- **`components/elo-chart.vue`** - Real-time rating chart

### Utilities
- **`utils/random-id.ts`** - ID generation
- **`utils/timeout.ts`** - Promise timeout wrapper
- **`utils/trim.ts`** - Template string indentation remover

---

## Data Models

### Core Types (from `utils/types.ts`)

```typescript
interface TestCase {
  prompt: string          // The test scenario
  expectedOutput: string  // Expected result (optional)
  id: string             // Unique identifier
}

interface Candidate {
  content: string  // The actual prompt text
  rating: number   // ELO rating (starts at 1000)
  sd: number       // Standard deviation (starts at 350)
  id: number       // Unique identifier
}

interface Battle {
  a: number        // Candidate ID A
  b: number        // Candidate ID B
  rounds: {
    testCase: TestCase
    generation: {
      a: string    // Output from candidate A
      b: string    // Output from candidate B
    }
    result: 'a' | 'b' | 'draw' | null
    settledAt?: Date
  }[]
  winner?: 'a' | 'b' | 'draw' | null
}

interface RatingIteration {
  iteration: number
  ratings: {
    rating: number
    sd: number
    promptId: number
  }[]
}
```

---

## State Management Pattern

### How State Works (IMPORTANT)

The app uses **`useSyncedState()`** (from `utils/synced-state.ts`) which creates:
1. **Vue reactive state** via `useState()` (Nuxt's state management)
2. **LocalStorage persistence** via `useLocalStorage()` from VueUse
3. **Bidirectional sync** between them

**Why?**
- Data persists across browser sessions
- SSR-compatible (server doesn't access localStorage)
- Reactive updates across components

### Key State Stores

**Auto Prompter** (`composables/auto-prompter.ts`):
```typescript
candidates      // Array of prompt candidates
description     // Task description
testCases       // Test scenarios
battles         // Battle history
ratingHistory   // ELO evolution over time
battlesToRun    // Remaining battles counter
```

**Settings** (`composables/settings.ts`):
```typescript
apiKey                  // OpenAI API key
simultaneousBattles     // Parallel battle count (1-6)
candidateGenerationPrompts  // Prompts for generating candidates
*GenerationModel        // Model selection (gpt-4, gpt-3.5-turbo)
*GenerationTemperature  // Temperature settings
rankingPrompt          // Judge prompt
startingRating         // Initial ELO (default: 1000)
startingSD            // Initial std dev (default: 350)
battleValue           // Points at stake (default: 100)
learningRate          // SD reduction (default: 0.96)
sampleAmount          // Monte Carlo samples (default: 10000)
```

---

## Core Algorithm Explained

### Battle Flow (in `composables/auto-prompter.ts`)

**1. Monte Carlo Matchmaking** (`pickNextCombatants()`)
```typescript
// Simulates 10,000 random draws from each candidate's normal distribution
// Picks candidates with highest probability of being #1
for (let i = 0; i < sampleAmount; i++) {
  for each candidate {
    samples[id] = randomNormal(mean: rating, dev: sd)
  }
  distribution[winner]++
}
// Select top 2 from distribution
```

**2. Battle Execution** (`runSingleBattle()`)
- For each test case (round):
  - Candidate A generates output
  - Candidate B generates output
  - Judge determines winner (or use embedding similarity)
  - Update scores

**3. Scoring Methods**

**a. LLM Judging** (when `expectedOutput` is empty):
```typescript
// Forces GPT to respond with only 'A' or 'B'
logitBias: { 32: 100, 33: 100 }  // Token IDs for 'A' and 'B'
maxTokens: 1
```

**b. Embedding Similarity** (when `expectedOutput` provided):
```typescript
scoreA = cosineSimilarity(embedding(outputA), embedding(expected))
scoreB = cosineSimilarity(embedding(outputB), embedding(expected))
// Draw if both < 0.7
```

**4. ELO Rating Update** (`updateRatings()`)
```typescript
expectedScore(A,B) = 1 / (1 + 10^((ratingB - ratingA) / 400))
roundValue = battleValue / numberOfTestCases
newRatingA = ratingA + roundValue * (score - expectedScore(A,B))
newRatingB = ratingB + roundValue * (1 - score - expectedScore(B,A))
newSD = oldSD * learningRate  // Minimum: 125
```

---

## Development Workflows

### Running Locally
```bash
bun install        # Install dependencies
bun run dev       # Start dev server (http://localhost:3000)
bun run build     # Production build
bun run preview   # Preview production build
```

### Adding a New Feature
1. **Identify where it belongs**:
   - UI component? → `components/`
   - Business logic? → `composables/`
   - Pure utility? → `utils/`
   - New page? → `pages/`

2. **Follow the composables pattern**:
   - Extract logic from components into composables
   - Use `useSyncedState()` if it needs persistence
   - Use `useAI()` for AI operations

3. **Type everything**:
   - Add types to `utils/types.ts`
   - No `any` types allowed
   - Use Vue 3 `<script setup lang="ts">`

### Modifying Battle Logic
⚠️ **Critical**: All battle logic lives in `composables/auto-prompter.ts`

**Common modifications**:
- Change ELO formula → edit `updateRatings()`
- Change matchmaking → edit `pickNextCombatants()`
- Change scoring → edit `getScore()`
- Add new AI operation → add function, use `ai.cursive.query()`

### Adding UI Components
- Use Nuxt UI components (`<UButton>`, `<UInput>`, `<UCard>`, etc.)
- Follow naming: `app-*` for main components, feature-specific prefix for sub-components
- Use UnoCSS utilities, not custom CSS
- Wrap heavy client features in `<ClientOnly>` with `<USkeleton>` fallback

---

## Important Conventions

### Code Style
- **4-space indentation** (enforced by ESLint)
- **@antfu/eslint-config** rules
- **Template string trimming**: Use `trim` utility from `utils/trim.ts`
  ```typescript
  import { trim } from '~/utils/trim'
  const prompt = trim`
    Multi-line
    String
  ` // Returns "Multi-line\nString"
  ```

### Component Patterns
- Use `<script setup lang="ts">` (Composition API)
- Destructure composables: `const { candidates, runBattle } = useAutoPrompter()`
- Emit events for parent communication
- Props with TypeScript interfaces

### Error Handling
- Use `resguard` for async operations:
  ```typescript
  const result = await resguard(dangerousOperation())
  if (result.error) {
    notification.error(result.error.message)
    return
  }
  ```

### AI Operations
- Always use timeout wrapper (from `utils/timeout.ts`)
- Use AbortController for cancellable operations
- Retry up to 5 times on failure
- Track costs in `useAI()` composable

### Parallel Execution
- Use `p-limit` for controlled concurrency:
  ```typescript
  import pLimit from 'p-limit'
  const limit = pLimit(simultaneousBattles)
  const tasks = items.map(item =>
    limit(async () => await process(item))
  )
  await Promise.all(tasks)
  ```

---

## Common Tasks & How to Approach Them

### Task: Add a new AI model option
1. Edit `composables/settings.ts` - add model to relevant arrays
2. Edit `pages/settings.vue` - add option to dropdowns
3. Test with small battles first

### Task: Modify ELO calculation
1. Read current formula in `composables/auto-prompter.ts:updateRatings()`
2. Modify the formula
3. Test with known scenarios (e.g., equal candidates should stay equal)
4. Consider adding a setting for new parameter

### Task: Add a new test case field
1. Update `TestCase` interface in `utils/types.ts`
2. Update `components/test-case-input.vue` - add input field
3. Update `composables/auto-prompter.ts` - handle new field in generation
4. Consider storage migration in `composables/storage-migration.ts`

### Task: Change UI styling
1. Use UnoCSS utilities (not custom CSS)
2. Check `app.config.ts` for theme colors
3. Use Nuxt UI component props for styling
4. Add custom UnoCSS shortcuts in `uno.config.ts` if needed

### Task: Debug battle results
1. Check `composables/auto-prompter.ts:runSingleBattle()`
2. Enable logging: `composables/log.ts` has debug utilities
3. Inspect battle objects in LocalStorage (browser DevTools)
4. Check if judging prompt in settings is appropriate

### Task: Optimize API costs
1. Reduce `simultaneousBattles` setting
2. Use `gpt-3.5-turbo` instead of `gpt-4` for generations
3. Use embedding-based scoring (cheaper than LLM judging)
4. Check `useAI()` for total cost tracking

---

## Watch Out For

### Common Pitfalls

1. **LocalStorage limits**
   - Browser limit: ~5-10MB
   - Large battle histories can exceed this
   - Solution: Add battle history pruning

2. **SSR vs Client-side**
   - LocalStorage doesn't exist on server
   - Always wrap in `<ClientOnly>` or check `process.client`
   - `useSyncedState()` handles this automatically

3. **AbortController cleanup**
   - Always abort on component unmount
   - Check `stopBattleController` pattern in auto-prompter

4. **Race conditions in parallel battles**
   - State updates must be synchronous
   - Use `battlesRunning.value++` not `battlesRunning.value = battlesRunning.value + 1`

5. **ELO edge cases**
   - SD can't go below 125 (minimum uncertainty)
   - Check for division by zero in expected score
   - Handle draws properly (0.5 points to each)

6. **API rate limits**
   - OpenAI has rate limits
   - `p-limit` controls concurrency but not rate
   - Consider adding exponential backoff

7. **Temperature = 0 issues**
   - Some models behave strangely at temperature 0
   - Recommend minimum 0.1

### Security Considerations

1. **API Key Storage**
   - Stored in LocalStorage (not secure)
   - Never commit API keys
   - Users responsible for their own keys

2. **XSS Prevention**
   - Vue auto-escapes template variables
   - Be careful with `v-html` (currently not used)

3. **Prompt Injection**
   - User prompts go directly to API
   - Judge prompt could be manipulated
   - Consider sandboxing or validation

---

## Testing Strategy

Currently, the app has **no automated tests**. When adding tests:

1. **Unit tests**: Test pure functions in `utils/`
2. **Composable tests**: Mock AI calls, test state updates
3. **Component tests**: Use `@vue/test-utils`
4. **E2E tests**: Use Playwright or Cypress

**Priority areas for testing**:
- ELO calculation (`updateRatings()`)
- Monte Carlo matchmaking (`pickNextCombatants()`)
- State persistence (synced-state pattern)
- Battle flow (mock AI responses)

---

## File Path Quick Reference

### Must-Read Files
- `/home/user/prompts-royale/composables/auto-prompter.ts` ⭐ CORE LOGIC
- `/home/user/prompts-royale/utils/types.ts` ⭐ TYPE DEFINITIONS
- `/home/user/prompts-royale/utils/synced-state.ts` ⭐ STATE PATTERN
- `/home/user/prompts-royale/composables/settings.ts` ⭐ CONFIGURATION

### Components
- `/home/user/prompts-royale/components/app-input-area.vue`
- `/home/user/prompts-royale/components/app-candidate-list.vue`
- `/home/user/prompts-royale/components/app-battle-list.vue`
- `/home/user/prompts-royale/components/candidate-list-item.vue`
- `/home/user/prompts-royale/components/elo-chart.vue`
- `/home/user/prompts-royale/components/test-case-input.vue`

### Pages
- `/home/user/prompts-royale/pages/index.vue`
- `/home/user/prompts-royale/pages/settings.vue`

### Configuration
- `/home/user/prompts-royale/nuxt.config.ts`
- `/home/user/prompts-royale/app.config.ts`
- `/home/user/prompts-royale/uno.config.ts`
- `/home/user/prompts-royale/package.json`

---

## Architecture Decisions

### Why Nuxt 3?
- SSR/SSG capabilities (though currently just SPA)
- File-based routing
- Auto-imports (composables, components, utils)
- Great DX with Vue DevTools

### Why Client-Side Only?
- Privacy: No data sent to backend
- Simplicity: No database, no auth
- Cost: Cloudflare Workers free tier
- User control: Own API keys, own data

### Why LocalStorage?
- Instant persistence
- No signup/login required
- Works offline (after first load)
- Simple state management

### Why Monte Carlo?
- Efficient exploration (focuses on uncertain candidates)
- Avoids redundant battles
- Converges faster than round-robin
- Probabilistic guarantees

### Why ELO?
- Well-understood rating system
- Handles transitive relationships (A > B > C)
- Adjusts for opponent strength
- Simple to implement and explain

---

## Future Improvements (Ideas)

- Export/import functionality (JSON download)
- Battle history pruning (auto-cleanup old battles)
- Multi-model comparison (test same prompt across models)
- Batch test case import (CSV/JSON)
- Advanced analytics (win rate, average scores)
- Prompt versioning (fork/branch prompts)
- Collaborative features (share battle arenas)
- Cost estimation before running battles

---

## Getting Help

- **Codebase Questions**: Read this file first, then explore linked files
- **Nuxt 3 Docs**: https://nuxt.com/docs
- **Vue 3 Docs**: https://vuejs.org/guide/
- **Nuxt UI Docs**: https://ui.nuxt.com/
- **UnoCSS Docs**: https://unocss.dev/
- **cursive-gpt Docs**: https://github.com/meistrari/cursive-gpt

---

## Quick Start Checklist for AI Assistants

When working on this codebase:

- [ ] Read `composables/auto-prompter.ts` to understand battle logic
- [ ] Check `utils/types.ts` for data structure definitions
- [ ] Understand `useSyncedState()` pattern for state persistence
- [ ] Use Bun commands (`bun install`, `bun run dev`)
- [ ] Follow 4-space indentation and ESLint rules
- [ ] Use UnoCSS utilities for styling
- [ ] Wrap AI operations with timeout and error handling
- [ ] Test changes with actual battles in dev environment
- [ ] Consider LocalStorage limits for large features
- [ ] Use `<ClientOnly>` for client-specific features

---

**Last Updated**: 2025-11-17
**Nuxt Version**: 3.6.2
**Primary Maintainer**: Check git commits for current maintainer
