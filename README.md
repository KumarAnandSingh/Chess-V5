# Chess Academy v5 🏆

A comprehensive chess learning platform with advanced performance tracking and professional-grade analytics.

![Chess Academy v5](https://img.shields.io/badge/version-5.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Node.js](https://img.shields.io/badge/node-%3E%3D20.19.0-brightgreen.svg)
![React](https://img.shields.io/badge/react-19.1.1-blue.svg)
![TypeScript](https://img.shields.io/badge/typescript-5.8-blue.svg)

## ✨ Features

### 🎯 Performance Tracking System
- **Performance Index (PI)**: 0-100 scale with detailed analytics
- **Star Ratings**: 0-3 stars based on game performance
- **Move Analysis**: Real-time evaluation of Inaccuracies, Mistakes, and Blunders
- **Session Progress**: Guest-friendly tracking without authentication
- **Boss Levels**: Special challenges with enhanced difficulty

### ♟️ Professional Chess Interface
- **Player Avatars**: Profile display with ratings and captured pieces
- **Move List Panel**: Opening names and algebraic notation
- **Captured Pieces**: Horizontal display with Unicode chess symbols
- **Action Controls**: Functional Hint, Undo, and Resign buttons
- **Clean UI**: Professional chess.com-style design

### 🎮 Game Features
- **20 Progressive Levels**: Structured difficulty progression
- **AI Bot Opponents**: Multiple personalities and playing styles
- **Real-time Analysis**: Move quality feedback during play
- **Post-game Analytics**: Detailed performance breakdown
- **Toast Notifications**: Aid usage warnings and star caps

## 🚀 Quick Start

### Prerequisites
- Node.js v20.19+
- npm v10+

### Installation
```bash
# Clone the repository
git clone https://github.com/KumarAnandSingh/Chess-V5.git
cd Chess-V5/frontend/frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

### Access
Open [http://localhost:5173](http://localhost:5173) in your browser.

## 📊 Performance System

### Performance Index Calculation
```
PI = 0.5×Result + 0.2×Quality + 0.2×Efficiency + 0.1×Time - Penalties
```

#### Components:
- **Result Score**: Win=100, Draw=60, Loss=0
- **Quality Score**: Based on move accuracy (I/M/B penalties)
- **Efficiency Score**: Move count vs par comparison
- **Time Score**: Average seconds per move evaluation
- **Penalties**: Aid usage deductions (15×hints + 10×undos)

### Star Rating System
- **3★**: Win + PI≥85 + No hints used
- **2★**: Win + PI≥65
- **1★**: (Win OR Draw) + PI≥50
- **Aid Penalties**: Regular levels max 2★, Boss levels max 1★

### Move Quality Thresholds
- **Inaccuracy**: Centipawn loss ≥40 and <80
- **Mistake**: Centipawn loss ≥80 and <150
- **Blunder**: Centipawn loss ≥150

## 🎯 Level System

### Standard Levels (1-20)
- Progressive difficulty with varying par moves
- Full aid availability (hints and undos)
- Standard star rating system

### Boss Levels (5, 10, 15)
- Enhanced difficulty challenges
- Stricter star caps when aids are used
- Special achievement recognition

## 🏗️ Architecture

### Why Custom Chess Engine? (Not Stockfish)

**TL;DR:** We built a custom minimax-based chess engine to avoid GPL licensing issues and maintain 100% commercial compatibility.

#### The Problem with Stockfish
- **Stockfish** is the world's strongest open-source chess engine
- Licensed under **GPL v3** (copyleft license)
- GPL requires any derivative work to also be GPL-licensed
- **Not safe for commercial/proprietary use** without legal complications
- Would force entire codebase to be open-sourced under GPL

#### Our Solution: Custom MIT-Licensed Engine
We implemented a lightweight chess engine using:
- **Minimax algorithm** with alpha-beta pruning
- **Material-based evaluation** (Pawn=1, Knight/Bishop=3, Rook=5, Queen=9)
- **Depth-limited search** (1-14 ply based on difficulty level)
- **Pure TypeScript/JavaScript** - no external engine dependencies
- **100% MIT Licensed** - completely safe for commercial use

#### Technical Advantages
✅ **GPL-Free**: No licensing restrictions
✅ **Lightweight**: ~200 lines vs Stockfish's 100,000+ lines
✅ **Fast Load**: No WASM file to download (Stockfish is ~10MB)
✅ **Customizable**: Full control over AI behavior and personality
✅ **VDI-Friendly**: Lower CPU usage, better for virtual environments
✅ **Browser-Native**: Runs directly in JavaScript, no Web Worker complexity

#### Performance Comparison
| Feature | Stockfish.js | Custom Engine |
|---------|-------------|---------------|
| License | GPL v3 ❌ | MIT ✅ |
| File Size | ~10 MB | ~20 KB |
| Strength (ELO) | 3000+ | 400-2100 |
| Load Time | 2-5 seconds | Instant |
| Commercial Use | Risky | Safe |
| Customization | Limited | Full control |

**For this learning platform**, our custom engine provides perfect difficulty for beginners to intermediate players (400-2100 ELO) without the GPL complications.

#### Engine Implementation
See `/frontend/frontend/src/services/aiEngine.ts` and `/frontend/frontend/src/services/chessEngine.ts` for complete implementation details.

---

### Core Components
```
src/
├── hooks/
│   └── usePerformanceTracking.ts    # Main tracking system
├── config/
│   └── levelConfig.ts               # Level configurations
├── components/
│   ├── chess/
│   │   ├── PlayVsComputer.tsx       # Main game component
│   │   ├── PlayerAvatar.tsx         # Player profiles
│   │   ├── MoveListPanel.tsx        # Move history
│   │   └── PerformanceAnalysisModal.tsx # Post-game analysis
│   └── ui/
│       └── ToastNotification.tsx    # Aid usage notifications
└── styles/
    └── design-tokens.css            # Design system
```

### Data Flow
1. **Game Start**: Initialize with level configuration
2. **Move Recording**: Real-time analysis and tracking
3. **Aid Usage**: Toast notifications and penalty tracking
4. **Game End**: PI calculation and star rating
5. **Session Storage**: Progress persistence until refresh

## 📱 Usage

### Starting a Game
1. Navigate to "Play with Bot"
2. Select difficulty level (1-20)
3. Choose bot personality
4. Begin playing with real-time tracking

### Understanding Performance
- **Green moves**: Excellent/Good play
- **Yellow moves**: Inaccuracies (minor errors)
- **Orange moves**: Mistakes (significant errors)
- **Red moves**: Blunders (major errors)

### Using Aids
- **Hint**: Shows suggested move (15 point penalty)
- **Undo**: Reverts last move (10 point penalty)
- **Toast warnings**: Immediate feedback on star cap impact

### Post-Game Analysis
- **Performance Summary**: PI score and star rating
- **Move Breakdown**: Quality analysis with timing
- **Key Moments**: Critical position highlights
- **Improvement Areas**: Specific feedback for growth

## 🔧 Development

### Scripts
```bash
npm run dev      # Start development server
npm run build    # Production build
npm run preview  # Preview production build
npm run lint     # Code linting
npm run test     # Run test suite
```

### Technology Stack

#### Frontend Framework
- **React 19.1.1** - Latest React with concurrent features
- **TypeScript 5.8** - Type-safe development
- **Vite 4.5** - Lightning-fast build tool (MIT License)

#### Chess Core (100% MIT/BSD Licensed)
- **chess.js 1.4.0** - Chess rules and validation (BSD-2-Clause)
- **react-chessboard 5.5.0** - Interactive board UI (MIT)
- **Custom Minimax Engine** - AI opponent logic (MIT, in-house)

#### UI & Styling (All MIT Licensed)
- **shadcn/ui** - Accessible component primitives
- **Radix UI** - Headless UI components
- **Tailwind CSS 3.4** - Utility-first styling
- **Framer Motion 12** - Smooth animations
- **Lucide React** - Beautiful icons

#### State & Data
- **Zustand 5.0** - Lightweight state management (MIT)
- **TanStack Query 5.85** - Server state management (MIT)
- **Axios 1.11** - HTTP client (MIT)

#### Development Tools
- **Vitest 3.2** - Unit testing (MIT)
- **Playwright 1.55** - E2E testing (Apache 2.0)
- **ESLint 9.0** - Code linting (MIT)

**All dependencies use permissive licenses (MIT/Apache 2.0/BSD) - 100% commercial-safe!**

### Performance Tracking Implementation
```typescript
// Start game with level configuration
const { startGame } = usePerformanceTracking();
const gameId = startGame(levelId);

// Record move analysis
const { recordMove } = usePerformanceTracking();
await recordMove(move, evalBefore, evalAfter, timeSpent);

// Handle aid usage
const { recordHint } = usePerformanceTracking();
recordHint(); // Triggers toast notification

// End game with results
const { endGame } = usePerformanceTracking();
const gameData = endGame(result, pgnString);
```

## 📚 Documentation

- **[Performance Tracking Guide](./frontend/frontend/PERFORMANCE_TRACKING.md)**: Complete system documentation
- **[Changelog](./CHANGELOG.md)**: Version history and updates
- **[Level Configuration](./frontend/frontend/src/config/levelConfig.ts)**: Level settings and boss mechanics

## 🎯 Quality Assurance

### Validated Features
- ✅ Exact PI calculation matching specifications
- ✅ Star rating system with aid penalties
- ✅ Boss level mechanics and restrictions
- ✅ Toast notifications for aid usage
- ✅ Session-based progress tracking
- ✅ Professional UI matching reference designs

### Test Coverage
- Performance calculation accuracy (±1 tolerance)
- Star rating edge cases and aid penalties
- Level progression and boss mechanics
- UI responsiveness and accessibility
- Cross-browser compatibility

## 🏆 Achievements

- **Complete Performance System**: Professional chess analytics
- **Session-Based Tracking**: No authentication required
- **Progressive Difficulty**: 20 structured levels with boss challenges
- **Professional UI**: Chess.com-style interface
- **Real-time Feedback**: Move quality analysis during play
- **Comprehensive Analytics**: Detailed post-game insights

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📞 Support

For questions or support, please open an issue on GitHub or contact the development team.

---

**Chess Academy v5** - Master the game with professional-grade analytics and tracking! 🚀