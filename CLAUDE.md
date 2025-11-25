# CLAUDE.md - AI Assistant Guide for Chess Academy V5

## Quick Reference

**Project**: Chess Academy V5 - GPL-free Chess Learning Platform
**License**: MIT (100% commercial-safe)
**Stack**: React 19.1.1, TypeScript 5.8, Vite 4.5, Custom Chess Engine
**Node**: ≥20.19.0, npm ≥10.0.0
**Working Directory**: `/home/user/Chess-V5`

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Critical Architecture Decisions](#critical-architecture-decisions)
3. [Repository Structure](#repository-structure)
4. [Development Workflows](#development-workflows)
5. [Key Files and Their Purpose](#key-files-and-their-purpose)
6. [Coding Conventions](#coding-conventions)
7. [Testing Strategy](#testing-strategy)
8. [Common Tasks](#common-tasks)
9. [What NOT to Do](#what-not-to-do)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### What is Chess Academy V5?

A comprehensive chess learning platform with:
- **20 progressive difficulty levels** (including boss levels at 5, 10, 15)
- **Performance tracking system** (Performance Index 0-100, 0-3 star ratings)
- **Custom GPL-free chess engine** (minimax-based, NOT Stockfish)
- **Real-time move analysis** (Excellent/Good/Inaccuracy/Mistake/Blunder)
- **Session-based progress tracking** (no authentication required for MVP)
- **Professional chess.com-style UI**

### Why This Project Exists

Educational chess platform designed for commercial use without GPL licensing restrictions. Built specifically to avoid Stockfish (GPL v3) and maintain 100% permissive licensing (MIT/BSD/Apache 2.0).

### Target Environment

- **Primary**: Web browsers (Chrome, Firefox, Safari, Edge)
- **Special**: VDI environments (JioPC Virtual Desktop)
- **Users**: Beginners to intermediate players (400-2200 ELO)

---

## Critical Architecture Decisions

### 1. Custom Chess Engine (NOT Stockfish) ⚠️

**CRITICAL**: This project uses a custom minimax-based chess engine, NOT Stockfish.

#### Why NOT Stockfish?
- **Stockfish is GPL v3** (copyleft license)
- GPL would force entire codebase to be GPL-licensed
- NOT safe for commercial/proprietary use
- Would require open-sourcing all code

#### Our Custom Engine
- **License**: MIT (in-house implementation)
- **Algorithm**: Minimax with alpha-beta pruning
- **Evaluation**: Material-based (P=1, N/B=3, R=5, Q=9)
- **Strength**: 400-2200 ELO (perfect for learning)
- **Files**:
  - `frontend/frontend/src/services/aiEngine.ts` (TrainingEngine class)
  - `frontend/frontend/src/services/chessEngine.ts` (Production API)

#### When Working with Chess Engine:
- ✅ Modify evaluation function for better AI behavior
- ✅ Add heuristics (development bonuses, capture preferences)
- ✅ Adjust difficulty levels (depth 1-14 ply)
- ❌ NEVER suggest using Stockfish.js or any GPL chess engine
- ❌ NEVER add external chess engine dependencies without license check

### 2. License Compliance ⚠️

**CRITICAL**: All dependencies MUST use permissive licenses (MIT/Apache 2.0/BSD/ISC).

#### Before Adding ANY Dependency:
```bash
# Check license
npm info <package-name> license

# Verify it's one of: MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC
```

#### Forbidden Licenses:
- ❌ GPL v2/v3
- ❌ AGPL (Affero GPL)
- ❌ Any copyleft license
- ❌ Unclear/missing licenses

#### Verify Compliance:
```bash
cd frontend/frontend
npx license-checker --onlyAllow 'MIT;Apache-2.0;BSD-2-Clause;BSD-3-Clause;ISC'
```

See [`LICENSE_COMPLIANCE.md`](./LICENSE_COMPLIANCE.md) for complete details.

### 3. Chess.js for Rules, Custom Engine for AI

- **chess.js** (BSD-2-Clause): Handles move validation, board state, game rules
- **Custom Engine** (MIT): Handles AI move selection, position evaluation
- These are TWO separate systems - don't confuse them

---

## Repository Structure

```
Chess-V5/
├── frontend/                   # Frontend application (main workspace)
│   └── frontend/
│       ├── src/
│       │   ├── components/
│       │   │   ├── chess/      # Main chess game components
│       │   │   │   ├── PlayVsComputer.tsx       # Main game component
│       │   │   │   ├── PlayerAvatar.tsx         # Player profiles
│       │   │   │   ├── MoveListPanel.tsx        # Move history
│       │   │   │   └── PerformanceAnalysisModal.tsx  # Post-game analytics
│       │   │   ├── ui/         # Reusable UI (shadcn/ui)
│       │   │   ├── layout/     # Header, Navigation
│       │   │   ├── auth/       # Authentication (future)
│       │   │   ├── ai/         # AI coach features
│       │   │   ├── multiplayer/  # Multiplayer components
│       │   │   └── lessons/    # Lesson system
│       │   ├── hooks/
│       │   │   ├── usePerformanceTracking.ts  # Performance Index tracking
│       │   │   ├── useChessGame.ts            # Game state management
│       │   │   └── useBotEngine.ts            # Chess engine interface
│       │   ├── services/
│       │   │   ├── chessEngine.ts       # 🎯 Custom AI engine (production API)
│       │   │   ├── aiEngine.ts          # 🎯 TrainingEngine class (core logic)
│       │   │   ├── performanceService.ts  # PI calculation utilities
│       │   │   ├── api.ts               # HTTP client
│       │   │   └── socketManager.ts     # WebSocket connections
│       │   ├── config/
│       │   │   ├── levelConfig.ts       # 🎯 Level definitions (1-20)
│       │   │   └── featureFlags.ts      # Feature toggles
│       │   ├── stores/
│       │   │   └── gameStore.ts         # Zustand state management
│       │   ├── types/
│       │   │   └── chess.types.ts       # TypeScript interfaces
│       │   └── styles/
│       │       ├── globals.css
│       │       └── design-tokens.css    # Design system
│       ├── tests/               # Playwright E2E tests
│       ├── package.json         # 🎯 Frontend dependencies
│       ├── vite.config.ts       # Vite configuration
│       ├── tsconfig.json        # TypeScript config
│       ├── playwright.config.ts # E2E test config
│       └── vitest.config.ts     # Unit test config
├── backend/                    # Backend server (Express + Socket.io)
│   ├── src/
│   ├── server.js               # Main server entry
│   └── package.json
├── database/                   # Database schemas (future)
├── ARCHITECTURE.md             # 🎯 Detailed architecture docs
├── README.md                   # 🎯 User-facing documentation
├── LICENSE_COMPLIANCE.md       # 🎯 License audit and compliance
├── DEVELOPMENT.md              # Development workflow guide
├── CHANGELOG.md                # Version history
├── package.json                # Root workspace config
└── .gitignore

🎯 = Critical files to understand
```

### Key Directories

- **`frontend/frontend/src/components/chess/`**: Main chess game UI
- **`frontend/frontend/src/services/`**: Business logic (engine, APIs, analytics)
- **`frontend/frontend/src/hooks/`**: React hooks (performance tracking, game state)
- **`frontend/frontend/src/config/`**: Configuration (levels, feature flags)
- **`frontend/frontend/tests/`**: E2E tests (Playwright)

---

## Development Workflows

### Git Branching Strategy

```
main branch
    ├── production (https://www.studyify.in)
    └── Auto-deploy on push to main

develop branch
    ├── staging/dev environment
    └── Integration branch for features

feature/[feature-name]
    ├── Individual feature development
    └── Merge to develop via PR
```

### Starting a New Feature

```bash
# Switch to develop and pull latest
git checkout develop
git pull origin develop

# Create feature branch
git checkout -b feature/performance-improvements
# or
git checkout -b feature/multiplayer-mode
# or
git checkout -b fix/pi-calculation-bug

# Start development
cd frontend/frontend
npm run dev
```

### Development Server

```bash
cd frontend/frontend
npm install          # Install dependencies
npm run dev          # Start dev server (http://localhost:5173)
npm run build        # Production build
npm run preview      # Preview production build
```

### Testing Workflow

```bash
# Unit tests (Vitest)
npm run test                # Run tests
npm run test:ui             # Interactive UI
npm run test:coverage       # Coverage report

# E2E tests (Playwright)
npm run test:e2e            # Run E2E tests
npm run test:e2e:ui         # Playwright UI mode
npm run test:e2e:headed     # Run with browser visible
```

### Code Quality

```bash
npm run lint                # ESLint checks
npm run type-check          # TypeScript type checking (if configured)
```

---

## Key Files and Their Purpose

### Configuration Files

| File | Purpose | When to Modify |
|------|---------|----------------|
| `package.json` | Dependencies, scripts, metadata | Adding new npm packages |
| `vite.config.ts` | Vite build configuration | Build optimizations, plugins |
| `tsconfig.json` | TypeScript compiler settings | Type checking rules |
| `playwright.config.ts` | E2E test configuration | Test settings, browsers |
| `vitest.config.ts` | Unit test configuration | Test environment setup |
| `eslint.config.js` | Linting rules | Code style enforcement |

### Core Source Files

| File | Purpose | Key Exports |
|------|---------|-------------|
| `services/chessEngine.ts` | Chess AI production API | `getChessEngine()`, `ChessEngine` class |
| `services/aiEngine.ts` | Core engine implementation | `TrainingEngine` class |
| `hooks/usePerformanceTracking.ts` | Performance Index tracking | `usePerformanceTracking()` hook |
| `config/levelConfig.ts` | Level definitions (1-20) | `levelConfigs`, `getBotLevel()` |
| `components/chess/PlayVsComputer.tsx` | Main game component | `PlayVsComputer` |

### Documentation Files

| File | Purpose | When to Read |
|------|---------|--------------|
| `README.md` | User-facing documentation | Understanding features |
| `ARCHITECTURE.md` | Technical architecture | Understanding system design |
| `LICENSE_COMPLIANCE.md` | License audit | Before adding dependencies |
| `DEVELOPMENT.md` | Development workflow | Setting up development |
| `CHANGELOG.md` | Version history | Understanding changes |

---

## Coding Conventions

### TypeScript Guidelines

#### Type Safety
```typescript
// ✅ Good: Explicit types
interface MoveAnalysis {
  move: string;
  quality: 'Excellent' | 'Good' | 'Inaccuracy' | 'Mistake' | 'Blunder';
  centipawnLoss: number;
  timeSpent: number;
}

// ❌ Bad: Any types
function analyzeMove(move: any): any {
  // ...
}

// ✅ Good: Proper typing
function analyzeMove(move: Move): MoveAnalysis {
  // ...
}
```

#### Interfaces vs Types
```typescript
// ✅ Use interfaces for object shapes
interface PlayerProfile {
  name: string;
  rating: number;
  avatar: string;
}

// ✅ Use types for unions, intersections, primitives
type MoveQuality = 'Excellent' | 'Good' | 'Inaccuracy' | 'Mistake' | 'Blunder';
type GameResult = 'win' | 'loss' | 'draw';
```

### React Component Patterns

#### Component Structure
```typescript
// ✅ Good: Functional component with proper typing
interface ChessBoardProps {
  position: string;  // FEN string
  onMove: (move: Move) => void;
  orientation?: 'white' | 'black';
}

export function ChessBoard({ position, onMove, orientation = 'white' }: ChessBoardProps) {
  // Hooks at top
  const [selectedSquare, setSelectedSquare] = useState<string | null>(null);

  // Event handlers
  const handleSquareClick = (square: string) => {
    // ...
  };

  // Render
  return (
    <div className="chess-board">
      {/* ... */}
    </div>
  );
}
```

#### Hooks Usage
```typescript
// ✅ Good: Custom hooks with clear naming
export function usePerformanceTracking() {
  const [gameId, setGameId] = useState<string | null>(null);
  const [moveHistory, setMoveHistory] = useState<MoveAnalysis[]>([]);

  const startGame = useCallback((levelId: number) => {
    const id = `game-${Date.now()}`;
    setGameId(id);
    return id;
  }, []);

  return { gameId, moveHistory, startGame };
}
```

### File Naming Conventions

- **Components**: PascalCase - `PlayVsComputer.tsx`, `PlayerAvatar.tsx`
- **Hooks**: camelCase with `use` prefix - `usePerformanceTracking.ts`
- **Services**: camelCase - `chessEngine.ts`, `performanceService.ts`
- **Types**: camelCase - `chess.types.ts`
- **Config**: camelCase - `levelConfig.ts`

### Import Organization

```typescript
// ✅ Good: Organized imports
// 1. External dependencies
import React, { useState, useEffect } from 'react';
import { Chess } from 'chess.js';
import { Chessboard } from 'react-chessboard';

// 2. Internal utilities/services
import { getChessEngine } from '@/services/chessEngine';
import { usePerformanceTracking } from '@/hooks/usePerformanceTracking';

// 3. Types
import type { MoveAnalysis, GameResult } from '@/types/chess.types';

// 4. Styles (if separate)
import './PlayVsComputer.css';
```

### CSS/Styling Conventions

```typescript
// ✅ Good: Tailwind utility classes with cn() helper
import { cn } from '@/lib/utils';

<div className={cn(
  "rounded-lg shadow-md p-4",
  isActive && "bg-blue-500 text-white",
  isDisabled && "opacity-50 cursor-not-allowed"
)}>
  {/* ... */}
</div>
```

### Code Comments

```typescript
// ✅ Good: Explain WHY, not WHAT
// Use normalized depth to maintain fast performance on low-end devices
const normalizedDepth = normalizeDepth(rawDepth);

// ❌ Bad: Redundant comments
// Set normalized depth
const normalizedDepth = normalizeDepth(rawDepth);

// ✅ Good: Document complex algorithms
/**
 * Calculates Performance Index using weighted formula:
 * PI = 0.5×Result + 0.2×Quality + 0.2×Efficiency + 0.1×Time - Penalties
 *
 * @param result - Game result (win=100, draw=60, loss=0)
 * @param quality - Move quality score (0-100)
 * @param efficiency - Move count efficiency (0-100)
 * @param time - Time management score (0-100)
 * @param penalties - Aid usage penalties (hints×15 + undos×10)
 * @returns Performance Index (0-100)
 */
function calculatePI(result, quality, efficiency, time, penalties) {
  // ...
}
```

---

## Testing Strategy

### Unit Tests (Vitest)

Located in: `frontend/frontend/src/**/*.test.ts`

```typescript
// Example: Testing performance calculation
import { describe, it, expect } from 'vitest';
import { calculatePI } from '@/services/performanceService';

describe('Performance Index Calculation', () => {
  it('should calculate PI correctly for a perfect game', () => {
    const pi = calculatePI({
      result: 100,    // Win
      quality: 100,   // Perfect moves
      efficiency: 100, // Optimal move count
      time: 100,      // Excellent time management
      penalties: 0    // No aids used
    });

    expect(pi).toBe(100);
  });

  it('should apply hint penalties correctly', () => {
    const pi = calculatePI({
      result: 100,
      quality: 100,
      efficiency: 100,
      time: 100,
      penalties: 15  // 1 hint used
    });

    expect(pi).toBe(85);
  });
});
```

### E2E Tests (Playwright)

Located in: `frontend/frontend/tests/`

```typescript
// Example: Testing game flow
import { test, expect } from '@playwright/test';

test('user can play a complete game', async ({ page }) => {
  await page.goto('http://localhost:5173');

  // Start game
  await page.click('text=Play with Bot');
  await page.click('text=Level 1');

  // Make a move
  await page.click('[data-square="e2"]');
  await page.click('[data-square="e4"]');

  // Verify move recorded
  await expect(page.locator('.move-list')).toContainText('e4');
});
```

### Test Coverage Goals

- **Unit tests**: 80%+ coverage for services, hooks, utilities
- **E2E tests**: Critical user flows (start game, make moves, use aids, end game)
- **Integration tests**: Component interactions (board + engine + tracking)

---

## Common Tasks

### Adding a New Difficulty Level

1. **Edit `config/levelConfig.ts`**:
```typescript
export const levelConfigs: LevelConfig[] = [
  // ... existing levels
  {
    id: 21,
    name: 'Level 21',
    botLevel: 10,  // Max bot strength
    parMoves: 35,
    isBoss: false,
  },
];
```

2. **Update UI** (if needed):
   - Level selection dropdown
   - Progress indicators

3. **Test**:
```bash
npm run test  # Unit tests
npm run test:e2e  # E2E tests
```

### Modifying Performance Index Calculation

1. **Edit `services/performanceService.ts`** or `hooks/usePerformanceTracking.ts`

2. **Formula** (current):
```typescript
PI = 0.5×Result + 0.2×Quality + 0.2×Efficiency + 0.1×Time - Penalties
```

3. **Update tests** in `performanceService.test.ts`

4. **Update documentation** in `README.md` (Performance System section)

### Adjusting Chess Engine Difficulty

1. **Edit `services/aiEngine.ts`** (TrainingEngine class)

2. **Modify depth levels**:
```typescript
// In aiEngine.ts
private normalizeDepth(depth: number): number {
  if (depth <= 2) return 1;   // Beginner (400-800 ELO)
  if (depth <= 6) return 2;   // Intermediate (800-1400 ELO)
  if (depth <= 10) return 3;  // Advanced (1400-1800 ELO)
  return 4;                   // Expert (1800-2200 ELO)
}
```

3. **Modify evaluation function**:
```typescript
// Add positional bonuses
const PIECE_SQUARE_TABLES = {
  pawn: [
    // Center pawns are more valuable
    [0, 0, 0, 0, 0, 0, 0, 0],
    [5, 5, 5, 5, 5, 5, 5, 5],
    [1, 1, 2, 3, 3, 2, 1, 1],
    // ...
  ]
};
```

4. **Test against various positions**

### Adding a UI Component

1. **Create component** in appropriate directory:
   - `components/chess/` - Chess-specific
   - `components/ui/` - Reusable UI primitives
   - `components/layout/` - Layout components

2. **Follow shadcn/ui patterns** for UI primitives:
```bash
# Install shadcn/ui component
npx shadcn@latest add button
npx shadcn@latest add dialog
```

3. **Use TypeScript interfaces**:
```typescript
interface NewComponentProps {
  title: string;
  onClose: () => void;
}

export function NewComponent({ title, onClose }: NewComponentProps) {
  return <div>{title}</div>;
}
```

### Debugging Performance Issues

1. **Check chess engine depth**:
```typescript
// In aiEngine.ts, add logging
console.log('Search depth:', depth, 'Normalized:', normalizedDepth);
```

2. **Profile with React DevTools**:
   - Install React DevTools browser extension
   - Check "Profiler" tab
   - Look for unnecessary re-renders

3. **Check bundle size**:
```bash
npm run build
# Check dist/ folder size
du -sh frontend/frontend/dist/
```

4. **Optimize imports** (use tree-shaking):
```typescript
// ✅ Good: Named imports
import { useState, useEffect } from 'react';

// ❌ Bad: Namespace imports (harder to tree-shake)
import * as React from 'react';
```

---

## What NOT to Do

### ❌ NEVER Do These Things

1. **NEVER add GPL dependencies**
   - Check license before `npm install <package>`
   - GPL will contaminate entire codebase
   - Use `npx license-checker` regularly

2. **NEVER suggest using Stockfish.js or any GPL chess engine**
   - Always use custom engine in `services/aiEngine.ts`
   - If asked about Stockfish, explain GPL licensing issue

3. **NEVER make breaking changes to existing APIs without discussion**
   - Especially `usePerformanceTracking`, `levelConfig`, `chessEngine`
   - Maintain backwards compatibility
   - Use feature flags for new behavior

4. **NEVER commit directly to `main` branch**
   - Always use feature branches
   - Create PR to `develop` first
   - Production (`main`) should only receive tested code

5. **NEVER ignore TypeScript errors**
   - Fix type errors, don't use `@ts-ignore`
   - If necessary, use proper type assertions with explanation

6. **NEVER remove existing tests without replacing them**
   - Update tests when refactoring
   - Maintain or improve test coverage

7. **NEVER hardcode secrets or API keys**
   - Use environment variables (`.env` files)
   - `.env` files are gitignored

8. **NEVER modify `package.json` without updating `package-lock.json`**
   - Use `npm install` to sync lock file
   - Commit both files together

### ⚠️ Caution Required

1. **Modifying Performance Index calculation**
   - Update tests
   - Update documentation
   - Consider impact on existing user data

2. **Changing level configurations**
   - Affects game balance
   - Update UI if needed
   - Test thoroughly

3. **Refactoring core components**
   - `PlayVsComputer.tsx`, `usePerformanceTracking`, `chessEngine`
   - Ensure backwards compatibility
   - Add comprehensive tests

4. **Updating major dependencies**
   - React, TypeScript, Vite
   - Check breaking changes
   - Test entire application

---

## Troubleshooting

### Common Issues

#### Issue: Chess engine is too slow

**Diagnosis**:
```typescript
// Add logging in services/aiEngine.ts
const startTime = performance.now();
const result = this.minimax(/* ... */);
console.log('Search took:', performance.now() - startTime, 'ms');
```

**Solutions**:
1. Reduce normalized depth in `normalizeDepth()`
2. Add time limits to search
3. Improve move ordering for better alpha-beta pruning

#### Issue: Performance Index calculation seems wrong

**Diagnosis**:
1. Check `usePerformanceTracking.ts` logic
2. Verify move quality classification thresholds
3. Check penalty calculations

**Solutions**:
1. Add logging to `calculatePI()`
2. Verify input values (result, quality, efficiency, time)
3. Check unit tests in `performanceService.test.ts`

#### Issue: Tests failing after dependency update

**Diagnosis**:
```bash
npm run test -- --reporter=verbose
```

**Solutions**:
1. Check for breaking changes in dependency changelog
2. Update test mocks/fixtures
3. Update TypeScript types

#### Issue: Build size is too large

**Diagnosis**:
```bash
npm run build
npx vite-bundle-visualizer
```

**Solutions**:
1. Check for duplicate dependencies
2. Use dynamic imports for large components
3. Optimize images and assets

#### Issue: Type errors in IDE but build succeeds

**Diagnosis**:
- IDE TypeScript version may differ from project version

**Solutions**:
```bash
# Use workspace TypeScript version
# In VS Code: Cmd+Shift+P → "TypeScript: Select TypeScript Version" → "Use Workspace Version"
```

---

## Performance Optimization Tips

### Code Splitting

```typescript
// ✅ Good: Lazy load heavy components
import { lazy, Suspense } from 'react';

const AnalysisBoard = lazy(() => import('./components/chess/AnalysisBoard'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <AnalysisBoard />
    </Suspense>
  );
}
```

### Memoization

```typescript
// ✅ Good: Memoize expensive calculations
import { useMemo } from 'react';

function ChessBoard({ position }) {
  const boardState = useMemo(() => {
    return parsePosition(position);  // Expensive operation
  }, [position]);

  return <Board state={boardState} />;
}
```

### Avoid Unnecessary Re-renders

```typescript
// ✅ Good: Stable references
import { useCallback } from 'react';

function Game() {
  const handleMove = useCallback((move) => {
    // Handle move
  }, []);

  return <ChessBoard onMove={handleMove} />;
}
```

---

## Environment Variables

### Development (.env.development)

```bash
VITE_API_URL=http://localhost:3000
VITE_WS_URL=ws://localhost:3000
VITE_ENV=development
```

### Production (.env.production)

```bash
VITE_API_URL=https://api.studyify.in
VITE_WS_URL=wss://api.studyify.in
VITE_ENV=production
```

### Accessing in Code

```typescript
const apiUrl = import.meta.env.VITE_API_URL;
const isDev = import.meta.env.DEV;
const isProd = import.meta.env.PROD;
```

---

## Useful Commands Reference

### Development
```bash
cd frontend/frontend
npm run dev          # Start dev server
npm run build        # Production build
npm run preview      # Preview production build
npm run lint         # Run ESLint
```

### Testing
```bash
npm run test                # Run unit tests
npm run test:ui             # Interactive test UI
npm run test:coverage       # Coverage report
npm run test:e2e            # E2E tests
npm run test:e2e:ui         # Playwright UI
npm run test:e2e:headed     # E2E with visible browser
```

### Maintenance
```bash
npm outdated                # Check for outdated packages
npm audit                   # Security audit
npx license-checker --summary  # Check licenses
npm run type-check          # TypeScript check (if configured)
```

### Git
```bash
git checkout develop
git pull origin develop
git checkout -b feature/my-feature
git add .
git commit -m "feat: add new feature"
git push origin feature/my-feature
```

---

## Additional Resources

### Documentation
- [README.md](./README.md) - User-facing docs, features, quick start
- [ARCHITECTURE.md](./ARCHITECTURE.md) - System architecture, engine design
- [LICENSE_COMPLIANCE.md](./LICENSE_COMPLIANCE.md) - License audit, compliance
- [DEVELOPMENT.md](./DEVELOPMENT.md) - Development workflow, best practices
- [CHANGELOG.md](./CHANGELOG.md) - Version history

### External Documentation
- [React 19 Docs](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Vite Guide](https://vitejs.dev/guide/)
- [chess.js API](https://github.com/jhlywa/chess.js/blob/master/README.md)
- [react-chessboard](https://github.com/Clariity/react-chessboard)
- [Vitest](https://vitest.dev/)
- [Playwright](https://playwright.dev/)

### Chess Programming Resources
- [Chess Programming Wiki](https://www.chessprogramming.org/Main_Page)
- [Minimax Algorithm](https://en.wikipedia.org/wiki/Minimax)
- [Alpha-Beta Pruning](https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning)

---

## Contact & Support

- **Repository**: https://github.com/KumarAnandSingh/Chess-V5
- **Issues**: https://github.com/KumarAnandSingh/Chess-V5/issues
- **License**: MIT

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-25 | Initial CLAUDE.md creation |

---

**Last Updated**: 2025-11-25
**Maintained By**: Chess Academy V5 Team

---

## Quick Tips for AI Assistants

### When Asked to...

**"Add Stockfish"** → Explain GPL licensing issue, use custom engine instead

**"Improve the chess AI"** → Modify `services/aiEngine.ts` (evaluation, depth, heuristics)

**"Add a new dependency"** → Check license first with `npm info <package> license`

**"Fix performance issues"** → Check engine depth, memoization, bundle size

**"Add a new level"** → Edit `config/levelConfig.ts`

**"Modify Performance Index"** → Edit `services/performanceService.ts`, update tests + docs

**"Create a new component"** → Follow TypeScript conventions, use shadcn/ui for UI primitives

**"Debug a test failure"** → Run with `--reporter=verbose`, check mocks and fixtures

**"Refactor code"** → Maintain backwards compatibility, update tests, use feature flags

**"Deploy to production"** → Merge to `develop` first, then to `main` after testing

---

**Remember**: This is a GPL-free, commercial-safe chess platform. Always verify licenses before adding dependencies!
