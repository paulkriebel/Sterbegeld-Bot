# Technical Architecture Specification

## Purpose

Define the technical foundation, architecture patterns, and technology choices for the Zeit-Timer web application.

## Technology Stack

### Frontend Core
- **React 18.3+** with **TypeScript 5.x**
  - Component-based architecture
  - Strong typing for reliability
  - Excellent developer experience
- **Vite 5.x** as build tool
  - Fast HMR (Hot Module Replacement)
  - Optimized production builds
  - Native ESM support

### Styling & UI
- **Tailwind CSS 3.x**
  - Utility-first approach for rapid development
  - Responsive design out of the box
  - Custom color palette configuration (Check24 blue inspiration)
- **CSS Animations** for blinking effect
  - Keyframe animations for timer completion feedback
  - Hardware-accelerated transforms

### State Management
- **Zustand 4.x** (recommended) OR **React Context + useReducer**
  - Lightweight state management
  - Minimal boilerplate
  - Excellent TypeScript support
  - **Decision:** Zustand preferred for cleaner API and dev tools

### Timer Logic
- **Native JavaScript `setInterval` / `requestAnimationFrame`**
  - High-precision timing with drift correction
  - Background tab handling with visibility API
- **Web Audio API** for cheering fans sound playback

### Development Tools
- **ESLint** + **Prettier** for code quality
- **TypeScript strict mode** enabled
- **Vitest** for unit testing
- **Playwright** for E2E testing

### Deployment & Hosting
- **Vercel** (primary recommendation)
  - Zero-config deployment from Git
  - Automatic HTTPS
  - Global CDN
  - Free tier sufficient for MVP
- **Alternative:** Netlify or CloudFlare Pages

### Version Control
- **Git** with GitHub/GitLab
- **Conventional Commits** for clean history

## Architecture Patterns

### Component Architecture
```
src/
├── components/           # React components
│   ├── Timer/
│   │   ├── Timer.tsx           # Main timer orchestrator
│   │   ├── TimerDisplay.tsx    # HH:MM:SS display
│   │   ├── TimerInput.tsx      # Input fields with spinners
│   │   ├── TimerControls.tsx   # Start/Pause/Reset buttons
│   │   └── TimerPresets.tsx    # Quick preset buttons
│   └── Layout/
│       └── AppLayout.tsx       # Main layout wrapper
├── hooks/                # Custom React hooks
│   ├── useTimer.ts             # Timer logic hook
│   ├── useAudio.ts             # Audio playback hook
│   └── useDocumentTitle.ts     # Browser tab title hook
├── store/                # State management
│   └── timerStore.ts           # Zustand store
├── utils/                # Utility functions
│   ├── timeFormat.ts           # Time formatting utilities
│   └── timerWorker.ts          # Web Worker for precise timing
├── assets/               # Static assets
│   └── sounds/
│       └── cheering-fans.mp3   # Celebration sound
├── styles/               # Global styles
│   └── globals.css
├── types/                # TypeScript types
│   └── timer.types.ts
├── App.tsx               # Root component
└── main.tsx              # Entry point
```

### State Management Design

**Timer State (Zustand Store):**
```typescript
interface TimerState {
  // Time configuration
  initialSeconds: number;      // Original time set by user
  remainingSeconds: number;    // Current countdown value
  
  // Timer status
  status: 'idle' | 'running' | 'paused' | 'completed';
  
  // Actions
  setTime: (hours: number, minutes: number, seconds: number) => void;
  start: () => void;
  pause: () => void;
  reset: () => void;
  tick: () => void;             // Decrement remaining time
  complete: () => void;         // Handle timer completion
}
```

### Data Flow

1. **User Input → State Update**
   - User adjusts time via input fields or spinners
   - `setTime()` action updates `initialSeconds` and `remainingSeconds`

2. **Start Timer → Interval Loop**
   - `start()` action sets status to 'running'
   - `setInterval` calls `tick()` every 1000ms
   - `tick()` decrements `remainingSeconds`

3. **Timer Display → Reactive Update**
   - `TimerDisplay` subscribes to `remainingSeconds`
   - Formats value to HH:MM:SS and renders

4. **Completion → Effects**
   - When `remainingSeconds` reaches 0, `complete()` is called
   - Status changes to 'completed'
   - `useAudio` hook plays cheering sound
   - CSS animation triggers blinking effect

5. **Pause/Resume → State Toggle**
   - `pause()` clears interval, preserves `remainingSeconds`
   - `start()` resumes countdown from current value

## Non-Functional Requirements

### Performance
- **Initial Load:** < 2 seconds on 3G connection
- **Timer Precision:** ±100ms accuracy over 60 minutes
- **Lighthouse Score:** 90+ across all metrics
- **Bundle Size:** < 200KB (gzipped)

### Accessibility (WCAG 2.1 AA)
- Keyboard navigation for all controls
- ARIA labels for screen readers
- Focus indicators visible
- Color contrast ratio ≥ 4.5:1
- Semantic HTML elements

### Browser Support
- Modern evergreen browsers (Chrome, Firefox, Safari, Edge)
- No specific legacy browser requirements
- Progressive enhancement approach

### Security
- No sensitive data handling (no backend/database)
- CSP (Content Security Policy) headers via Vercel config
- HTTPS enforced
- No third-party scripts/analytics (privacy-first)

### Responsiveness
- Mobile-first design
- Breakpoints:
  - Mobile: < 640px
  - Tablet: 640px - 1024px
  - Desktop: > 1024px

## Implementation Constraints

### Audio Playback
- Sound file must be preloaded to avoid delay
- Autoplay restrictions: requires user interaction before first sound
- Fallback: visual-only feedback if audio fails

### Background Timer Accuracy
- Browsers throttle timers in inactive tabs
- Solution: Use `document.visibilityState` to detect tab visibility
- On visibility change, recalculate elapsed time based on timestamps

### Time Drift Correction
- `setInterval` is not perfectly accurate
- Solution: Store start timestamp, calculate drift on each tick
- Adjust interval dynamically to maintain accuracy

## Architecture Decisions Record (ADR)

### ADR-001: Zustand over Redux
- **Decision:** Use Zustand for state management
- **Rationale:** Minimal boilerplate, excellent TypeScript support, sufficient for single-timer use case
- **Consequences:** Easier onboarding, faster development, less code to maintain

### ADR-002: Vite over Create React App
- **Decision:** Use Vite as build tool
- **Rationale:** Faster dev server, better DX, modern ESM-first approach
- **Consequences:** Instant HMR, smaller bundle sizes, better performance

### ADR-003: Web Audio API over HTML5 Audio
- **Decision:** Use Web Audio API for sound playback
- **Rationale:** More control, better mobile support, lower latency
- **Consequences:** Slightly more complex setup, better UX overall

### ADR-004: CSS Animations over JavaScript
- **Decision:** Use CSS keyframe animations for blinking effect
- **Rationale:** Better performance (GPU-accelerated), declarative, easier to maintain
- **Consequences:** Smooth animations, lower CPU usage

### ADR-005: Client-Only (No Backend)
- **Decision:** Pure frontend application, no backend/database
- **Rationale:** Simplicity, no server costs, instant deployment, privacy-first
- **Consequences:** No persistent data, no analytics, but faster MVP

## Deployment Strategy

### Vercel Configuration
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite",
  "env": {
    "NODE_ENV": "production"
  }
}
```

### CI/CD Pipeline
1. **Commit to main branch** → triggers Vercel build
2. **Build steps:**
   - Install dependencies (`npm ci`)
   - Run TypeScript type checking
   - Run linting (ESLint)
   - Run unit tests (Vitest)
   - Build production bundle (Vite)
3. **Deploy to Vercel CDN**
4. **Preview deployments** for pull requests

### Environment Management
- **Development:** Local Vite dev server (`npm run dev`)
- **Staging:** Vercel preview deployments
- **Production:** Vercel production domain

## Risks & Mitigations

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Timer drift over long durations | Medium | Medium | Implement timestamp-based drift correction |
| Audio doesn't play on mobile | High | Low | Require user interaction before sound, provide visual fallback |
| Browser throttles background timers | High | Medium | Use visibility API + timestamp-based recalculation |
| Large bundle size | Low | Low | Code-splitting, lazy loading, tree-shaking via Vite |

## Future Technical Considerations

- **Service Worker** for offline functionality
- **Web Workers** for timer logic isolation (prevent UI blocking)
- **IndexedDB** for timer history persistence
- **Web Notifications API** for background notifications
- **PWA manifest** for "Add to Home Screen" capability
