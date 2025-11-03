# ⏱️ Zeit-Timer

A simple, elegant countdown timer web application with celebration effects built with React, TypeScript, and TailwindCSS.

## ✨ Features

- ⏱️ **Flexible Time Input:** Set time using manual input, spinner controls, or quick presets (5, 10, 25 minutes)
- ▶️ **Timer Control:** Start, pause, resume, and reset functionality
- 🎉 **Celebratory Completion:** Cheering fans sound + blinking animation when timer completes
- ⌨️ **Keyboard Shortcuts:** Full keyboard accessibility (Space, Escape, Arrow keys)
- 📱 **Responsive Design:** Beautiful UI on desktop, tablet, and mobile
- 🎨 **Modern Aesthetic:** Clean interface inspired by Check24 blue color palette
- ♿ **Accessibility First:** WCAG AA compliant, screen reader support, keyboard navigation

## 🚀 Quick Start

### Prerequisites

- **Node.js 20+** (LTS recommended)
- **npm 10+** (comes with Node.js)
- **Git**

### Installation

1. **Install Node.js** (if not already installed):
   ```bash
   # macOS (using Homebrew)
   brew install node@20
   
   # Or download from: https://nodejs.org/
   ```

2. **Install Dependencies:**
   ```bash
   npm install
   ```

3. **Start Development Server:**
   ```bash
   npm run dev
   ```
   
   The app will open at `http://localhost:5173`

## 📦 Available Scripts

- `npm run dev` - Start Vite development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint
- `npm run lint:fix` - Fix ESLint errors automatically
- `npm run type-check` - Run TypeScript type checking
- `npm run test` - Run unit tests with Vitest
- `npm run test:ui` - Run tests with UI
- `npm run test:e2e` - Run E2E tests with Playwright
- `npm run test:e2e:ui` - Run E2E tests with UI
- `npm run format` - Format code with Prettier

## 🏗️ Project Structure

```
src/
├── components/
│   ├── Timer/
│   │   ├── Timer.tsx              # Main timer orchestrator
│   │   ├── TimerDisplay.tsx       # HH:MM:SS display
│   │   ├── TimerInput.tsx         # Input fields with spinners
│   │   ├── TimerControls.tsx      # Start/Pause/Reset buttons
│   │   └── TimerPresets.tsx       # Quick preset buttons
│   └── Layout/
│       └── AppLayout.tsx          # Page layout wrapper
├── hooks/
│   ├── useTimer.ts                # Timer logic hook
│   ├── useAudio.ts                # Audio playback hook
│   └── useDocumentTitle.ts        # Tab title updates
├── store/
│   └── timerStore.ts              # Zustand state management
├── utils/
│   └── timeFormat.ts              # Time formatting helpers
├── assets/
│   └── sounds/
│       └── cheering-fans.mp3      # Completion sound
├── types/
│   └── timer.types.ts             # TypeScript types
└── styles/
    └── globals.css                # Global styles & animations
```

## 🧪 Testing

This project follows **Test-Driven Development (TDD)** methodology.

### Running Tests

```bash
# Run all unit tests
npm run test

# Run tests in watch mode
npm run test -- --watch

# Run tests with UI
npm run test:ui

# Run E2E tests
npm run test:e2e
```

### Test Coverage

```bash
npm run test -- --coverage
```

## 🎨 Tech Stack

- **Frontend:** React 18+ with TypeScript
- **Build Tool:** Vite 5.x
- **Styling:** Tailwind CSS 3.x
- **State Management:** Zustand 4.x
- **Testing:** Vitest (unit) + Playwright (E2E)
- **Code Quality:** ESLint + Prettier
- **Deployment:** Vercel

## 🔧 Development

### Code Style

This project uses:
- **ESLint** for linting
- **Prettier** for code formatting
- **TypeScript strict mode** for type safety

Format your code before committing:
```bash
npm run format
npm run lint:fix
```

### Making Changes

1. Create a feature branch
2. Write tests first (TDD approach)
3. Implement the feature
4. Ensure all tests pass
5. Run linter and formatter
6. Create a pull request

## 📋 Implementation Status

### ✅ Completed
- [x] Project scaffolding and configuration
- [x] Tailwind CSS setup with Check24 blue palette
- [x] TypeScript types and interfaces
- [x] Time formatting utilities (`formatTime`, `calculateSeconds`)
- [x] Zustand timer store with all actions
- [x] Comprehensive unit tests for utilities and store

### 🚧 In Progress
- [ ] Timer Display component
- [ ] Timer Input component with spinners
- [ ] Timer Controls component
- [ ] Timer Presets component
- [ ] Audio integration (Web Audio API)
- [ ] Visual effects (blinking animation)
- [ ] Keyboard shortcuts
- [ ] E2E tests

### 📝 Planned
- [ ] Performance optimization
- [ ] Accessibility audit
- [ ] Cross-browser testing
- [ ] Vercel deployment
- [ ] CI/CD pipeline (GitHub Actions)

## 🌐 Deployment

### Deploy to Vercel

1. **Install Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Deploy:**
   ```bash
   vercel
   ```

3. **Deploy to Production:**
   ```bash
   vercel --prod
   ```

## 📖 Documentation

- **Specifications:** See [`SPECS.md`](./SPECS.md) for detailed requirements
- **Implementation Plan:** See [`plan.md`](./plan.md) for TDD implementation steps
- **Specs Directory:** See [`specs/`](./specs/) for individual specification files

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Write tests for your changes
4. Implement your feature
5. Ensure all tests pass (`npm run test`)
6. Commit your changes (`git commit -m 'feat: add amazing feature'`)
7. Push to the branch (`git push origin feature/amazing-feature`)
8. Open a Pull Request

### Commit Convention

This project uses [Conventional Commits](https://www.conventionalcommits.org/):
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `test:` Adding or updating tests
- `refactor:` Code refactoring
- `style:` Code style changes (formatting)
- `chore:` Build process or auxiliary tool changes

## 📄 License

MIT License - feel free to use this project for learning or personal use.

## 👤 Author

**Paul Kriebel**

## 🙏 Acknowledgments

- Check24 for design inspiration
- React team for excellent documentation
- Zustand for simple state management
- Vite for blazing fast development experience

---

**Status:** 🚧 In Active Development (Phase 2 of 12)

For questions or issues, please check the [specifications](./SPECS.md) or [implementation plan](./plan.md).
