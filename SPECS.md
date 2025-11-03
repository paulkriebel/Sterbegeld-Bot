# Zeit-Timer Web Application - Specifications

**Version:** 1.0.0  
**Last Updated:** November 3, 2025  
**Status:** ✅ Specification Complete - Ready for Implementation

---

## 📋 Project Overview

**Zeit-Timer** is a simple, elegant countdown timer web application that allows users to set a specific duration (hours, minutes, seconds) and visually track the remaining time. When the timer reaches zero, users are rewarded with an auditory celebration (cheering fans sound) and a subtle visual blinking effect.

### Key Features

- ⏱️ **Flexible Time Input:** Set time using manual input, spinner controls, or quick presets (5, 10, 25 minutes)
- ▶️ **Timer Control:** Start, pause, resume, and reset functionality
- 🎉 **Celebratory Completion:** Cheering fans sound + blinking animation when timer completes
- ⌨️ **Keyboard Shortcuts:** Full keyboard accessibility (Space, Escape, Arrow keys)
- 📱 **Responsive Design:** Beautiful UI on desktop, tablet, and mobile
- 🎨 **Modern Aesthetic:** Clean interface inspired by Check24 blue color palette
- ♿ **Accessibility First:** WCAG AA compliant, screen reader support, keyboard navigation

### Technology Stack

- **Frontend:** React 18+ with TypeScript
- **Build Tool:** Vite 5.x
- **Styling:** Tailwind CSS 3.x
- **State Management:** Zustand
- **Testing:** Vitest (unit), Playwright (E2E)
- **Deployment:** Vercel (CDN + automatic HTTPS)

### Target Audience

- **Primary:** Professionals and students seeking productivity tools (Pomodoro technique, focus sessions)
- **Secondary:** Home users for everyday timing needs (cooking, workouts)
- **Tertiary:** Anyone needing a simple, reliable countdown timer

---

## 📚 Specification Index

| # | Specification File | Description |
|---|-------------------|-------------|
| 1 | [Product Overview](specs/01-product-overview.md) | Purpose, business goals, target audience, user journey, success metrics, and project scope |
| 2 | [Technical Architecture](specs/02-technical-architecture.md) | Tech stack, architecture patterns, state management, component structure, and technical decisions |
| 3 | [UI/UX Design](specs/03-ui-ux-design.md) | Visual design system, color palette, typography, component specifications, interaction patterns, and accessibility |
| 4 | [Timer Functionality](specs/04-timer-functionality.md) | Timer state machine, countdown logic, input validation, keyboard shortcuts, and edge case handling |
| 5 | [Audio & Visual Effects](specs/05-audio-visual-effects.md) | Completion celebration effects: cheering fans sound, blinking animation, accessibility considerations |
| 6 | [Deployment & Operations](specs/06-deployment-operations.md) | Hosting (Vercel), CI/CD pipeline, environment management, monitoring, security, and maintenance |

---

## 🎯 Core User Flow

```
1. User lands on page
   ↓
2. User sets timer (manual input / spinners / preset button)
   ↓
3. User clicks "Start Timer" (or presses Space)
   ↓
4. Timer counts down in real-time (HH:MM:SS display)
   ↓
5. User can pause/resume at any time
   ↓
6. Timer reaches 00:00:00
   ↓
7. 🎉 Cheering fans sound plays + blinking animation
   ↓
8. User resets timer (Escape key or Reset button)
   ↓
9. User starts new timer
```

---

## ✨ Functional Requirements Summary

### FR-001: Time Setting
- Manual input fields (hours, minutes, seconds)
- Spinner controls (increment/decrement buttons)
- Quick preset buttons (5, 10, 25 minutes)
- Input validation (0-99 hours, 0-59 minutes/seconds)

### FR-002: Timer Control
- Start, pause, resume, and reset functionality
- Button text changes dynamically ("Start Timer" → "Pause" → "Resume")
- Disable input fields while timer is running
- Reset returns timer to initial value

### FR-003: Countdown Display
- Large, readable HH:MM:SS format (always show hours, even 00)
- Updates every second with high precision (±100ms accuracy)
- Visible from any part of the page
- Monospace font for consistent digit width

### FR-004: Completion Effects
- **Audio:** Cheering fans sound plays once (Web Audio API)
- **Visual:** Subtle blinking animation (5 iterations over 3-4 seconds)
- **Fallback:** Visual-only if audio blocked by browser
- **Accessibility:** Respects `prefers-reduced-motion` setting

### FR-005: Keyboard Accessibility
- **Space:** Start/Pause/Resume
- **Escape:** Reset
- **Arrow Up/Down:** Increment/decrement focused input
- **Tab/Shift+Tab:** Navigate between elements
- All functionality accessible without mouse

### FR-006: Background Operation
- Timer continues counting when tab is inactive
- Timestamp-based calculation prevents drift
- Browser tab title shows remaining time (e.g., "05:23 - Zeit Timer")

### FR-007: Responsive Design
- Mobile-first approach
- Breakpoints: < 640px (mobile), 640-1024px (tablet), > 1024px (desktop)
- Touch-friendly buttons (min 44x44px tap targets)

---

## 🚀 Non-Functional Requirements Summary

### Performance
- **Initial Load:** < 2 seconds on 3G
- **Bundle Size:** < 200KB (gzipped)
- **Timer Precision:** ±100ms over 60 minutes
- **Lighthouse Score:** 90+ (all categories)

### Accessibility (WCAG 2.1 AA)
- Keyboard navigation for all controls
- ARIA labels and live regions
- Color contrast ratio ≥ 4.5:1
- Screen reader compatible
- Focus indicators visible

### Security
- HTTPS enforced (automatic via Vercel)
- Security headers configured (CSP, X-Frame-Options, etc.)
- No sensitive data handling (client-only app)
- Regular dependency audits (`npm audit`)

### Browser Support
- Modern evergreen browsers (Chrome, Firefox, Safari, Edge)
- No legacy browser requirements
- Progressive enhancement approach

---

## 📐 Architecture Highlights

### Component Structure
```
src/
├── components/
│   ├── Timer/
│   │   ├── Timer.tsx              # Main orchestrator
│   │   ├── TimerDisplay.tsx       # HH:MM:SS display
│   │   ├── TimerInput.tsx         # Input fields with spinners
│   │   ├── TimerControls.tsx      # Start/Pause/Reset buttons
│   │   └── TimerPresets.tsx       # Quick preset buttons
│   └── Layout/
│       └── AppLayout.tsx          # Page layout wrapper
├── hooks/
│   ├── useTimer.ts                # Timer logic
│   ├── useAudio.ts                # Audio playback
│   └── useDocumentTitle.ts        # Tab title updates
├── store/
│   └── timerStore.ts              # Zustand state management
├── utils/
│   └── timeFormat.ts              # Time formatting helpers
└── assets/
    └── sounds/
        └── cheering-fans.mp3      # Completion sound
```

### State Management (Zustand)
```typescript
interface TimerState {
  initialSeconds: number;
  remainingSeconds: number;
  status: 'idle' | 'running' | 'paused' | 'completed';
  
  setTime: (h: number, m: number, s: number) => void;
  start: () => void;
  pause: () => void;
  reset: () => void;
  tick: () => void;
  complete: () => void;
}
```

---

## 🎨 Design System Summary

### Color Palette
- **Primary Blue:** `#003063` (background)
- **Accent Blue:** `#0066CC` (buttons, interactive elements)
- **White:** `#FFFFFF` (card background, text)
- **Gray 900:** `#111827` (timer display text)
- **Success Green:** `#10B981` (completion state, subtle use)

### Typography
- **Primary Font:** Inter, system-ui, sans-serif
- **Monospace (Timer):** Roboto Mono, SF Mono, Consolas
- **Timer Display:** 96px (desktop), 60px (mobile), bold (700)
- **Button Text:** 18px, semibold (600)

### Layout
- White card (500px max width) centered on blue background
- Elevated shadow for depth
- Vertical layout with consistent 24px spacing
- Responsive padding (48px desktop, 24px mobile)

---

## 🔄 CI/CD & Deployment

### Deployment Pipeline
1. **Code Push** → GitHub repository
2. **CI Runs:** Lint, type-check, unit tests, build, E2E tests
3. **Deploy:** Automatic deployment to Vercel
4. **Preview:** Pull requests get unique preview URLs
5. **Production:** Merge to `main` deploys to production

### Environments
- **Development:** Local (`localhost:5173`)
- **Preview:** PR deployments (`zeit-timer-pr-123.vercel.app`)
- **Staging:** `develop` branch → staging URL
- **Production:** `main` branch → `zeit-timer.vercel.app`

### Hosting: Vercel
- **Free Tier:** Sufficient for MVP
- **CDN:** Global edge network (100+ locations)
- **HTTPS:** Automatic SSL certificates
- **Rollback:** Instant rollback via dashboard

---

## ✅ Acceptance Criteria

### Critical Path: 5-Minute Timer
- [ ] User clicks "5 Min" preset button
- [ ] Input fields populate with 0h 5m 0s
- [ ] User clicks "Start Timer"
- [ ] Timer counts down: 05:00, 04:59, 04:58, ... 00:00
- [ ] At 00:00: cheering sound plays + blinking animation
- [ ] User clicks "Reset"
- [ ] Timer returns to 05:00, ready to start again

### Pause/Resume Flow
- [ ] User starts timer
- [ ] User pauses timer mid-countdown
- [ ] Timer freezes at current value
- [ ] User resumes timer
- [ ] Timer continues from paused value (not from beginning)

### Keyboard Accessibility
- [ ] All controls accessible via Tab key
- [ ] Space key starts/pauses timer
- [ ] Escape key resets timer
- [ ] Arrow keys adjust input values
- [ ] Focus indicators clearly visible

### Cross-Browser & Responsive
- [ ] Works on Chrome, Firefox, Safari, Edge
- [ ] Mobile layout adapts correctly (< 640px)
- [ ] Touch targets meet 44x44px minimum
- [ ] Readable on small screens (320px width)

---

## 📝 Open Questions & Future Work

### Open Questions
None at this time. All requirements have been clarified during discovery phase.

### Future Enhancements (V2+)

#### Tier 1: High Priority
- **Timer History:** Log completed timers with timestamps
- **Custom Presets:** Allow users to configure their own preset values
- **Sound Customization:** Select from multiple completion sounds
- **Dark Mode:** Toggle for dark theme preference

#### Tier 2: Medium Priority
- **Browser Notifications:** Desktop notifications when tab is inactive
- **PWA Support:** Service worker for offline functionality, "Add to Home Screen"
- **Timer Persistence:** Save state to localStorage (survive page refresh)
- **Progress Ring:** Circular visual progress indicator around timer display

#### Tier 3: Nice to Have
- **Multiple Timers:** Run several timers simultaneously
- **Intervals/Loops:** Auto-restart timer after completion
- **Internationalization:** Multi-language support (German, English, Spanish)
- **Analytics:** Privacy-friendly usage tracking (Plausible, Fathom)
- **Export Data:** Download timer history as CSV/JSON

---

## 🛠️ Development Setup

### Prerequisites
- Node.js 20+ (LTS recommended)
- npm 10+ or yarn 1.22+
- Git

### Quick Start
```bash
# Clone repository
git clone https://github.com/your-org/zeit-timer.git
cd zeit-timer

# Install dependencies
npm install

# Start development server
npm run dev
# → Open http://localhost:5173

# Run tests
npm run test          # Unit tests (Vitest)
npm run test:e2e      # E2E tests (Playwright)

# Build for production
npm run build
npm run preview       # Preview production build locally
```

### NPM Scripts
- `npm run dev` - Start Vite dev server
- `npm run build` - Build production bundle
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run type-check` - TypeScript type checking
- `npm run test` - Run unit tests
- `npm run test:e2e` - Run E2E tests
- `npm run format` - Format code with Prettier

---

## 📊 Project Timeline Estimate

### Phase 1: Foundation (Week 1)
- [ ] Project scaffolding (Vite + React + TypeScript)
- [ ] Tailwind CSS configuration
- [ ] Basic component structure
- [ ] Zustand store setup

### Phase 2: Core Functionality (Week 2)
- [ ] Timer logic implementation (countdown, pause, reset)
- [ ] Input components with validation
- [ ] Preset buttons
- [ ] Timer display with formatting

### Phase 3: Effects & Polish (Week 3)
- [ ] Audio integration (Web Audio API)
- [ ] Blinking animation
- [ ] Keyboard shortcuts
- [ ] Tab title updates

### Phase 4: Testing & Deployment (Week 4)
- [ ] Unit tests (Vitest)
- [ ] E2E tests (Playwright)
- [ ] Accessibility audit
- [ ] Vercel deployment setup
- [ ] CI/CD pipeline (GitHub Actions)

**Total Estimated Time:** 3-4 weeks (1 developer, part-time)

---

## 📞 Contact & Support

**Project Owner:** Paul Kriebel  
**Repository:** (To be created)  
**Documentation:** This SPECS.md + individual spec files in `specs/`

For questions or clarifications, please refer to the detailed specification files linked in the [Specification Index](#-specification-index) above.

---

## 🔖 Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025-11-03 | Initial specification complete - all 6 specification files created, ready for implementation |

---

**Next Steps:**
1. ✅ Specifications complete
2. ⏳ **Generate implementation plan** (see below)
3. ⏳ Begin Phase 1 development
4. ⏳ Iterate based on testing and feedback

---

## 📋 Implementation Plan

Below is a granular implementation plan broken down by phase, focus area, key deliverables, related specs, and status.

| Phase | Focus Area | Key Deliverables | Related Specs | Status |
|-------|-----------|------------------|---------------|--------|
| **Phase 1: Foundation** | | | | |
| 1.1 | Project Scaffolding | - Initialize Vite + React + TypeScript project<br>- Configure `tsconfig.json` (strict mode)<br>- Setup folder structure (`src/components`, `hooks`, `store`, etc.) | [02-technical-architecture.md](specs/02-technical-architecture.md) | TBD |
| 1.2 | Tailwind CSS Setup | - Install and configure Tailwind CSS<br>- Define custom color palette (Check24 blue tones)<br>- Configure font families (Inter, Roboto Mono)<br>- Setup global styles | [02-technical-architecture.md](specs/02-technical-architecture.md)<br>[03-ui-ux-design.md](specs/03-ui-ux-design.md) | TBD |
| 1.3 | State Management | - Install Zustand<br>- Create `timerStore.ts` with TimerState interface<br>- Implement store actions (setTime, start, pause, reset, tick, complete) | [02-technical-architecture.md](specs/02-technical-architecture.md)<br>[04-timer-functionality.md](specs/04-timer-functionality.md) | TBD |
| 1.4 | Base Layout | - Create `AppLayout.tsx` component<br>- Implement blue background with centered white card<br>- Setup responsive breakpoints (mobile, tablet, desktop) | [03-ui-ux-design.md](specs/03-ui-ux-design.md) | TBD |
| 1.5 | Dev Tools Setup | - Configure ESLint + Prettier<br>- Setup Vitest for unit testing<br>- Install Playwright for E2E testing<br>- Create NPM scripts (lint, test, format) | [02-technical-architecture.md](specs/02-technical-architecture.md)<br>[06-deployment-operations.md](specs/06-deployment-operations.md) | TBD |
| **Phase 2: Core Timer Functionality** | | | | |
| 2.1 | Timer Display Component | - Create `TimerDisplay.tsx`<br>- Implement HH:MM:SS formatting (`formatTime` utility)<br>- Style with monospace font, large size<br>- Add ARIA live region for accessibility | [03-ui-ux-design.md](specs/03-ui-ux-design.md)<br>[04-timer-functionality.md](specs/04-timer-functionality.md) | TBD |
| 2.2 | Timer Input Component | - Create `TimerInput.tsx` with three input fields (H, M, S)<br>- Implement spinner controls (up/down buttons)<br>- Add input validation (0-99 hours, 0-59 min/sec)<br>- Handle keyboard input (Arrow keys, Tab navigation) | [03-ui-ux-design.md](specs/03-ui-ux-design.md)<br>[04-timer-functionality.md](specs/04-timer-functionality.md) | TBD |
| 2.3 | Preset Buttons | - Create `TimerPresets.tsx` with 5, 10, 25 min buttons<br>- Wire up to store's `setTime` action<br>- Style with accent blue borders, hover effects | [03-ui-ux-design.md](specs/03-ui-ux-design.md)<br>[04-timer-functionality.md](specs/04-timer-functionality.md) | TBD |
| 2.4 | Timer Controls | - Create `TimerControls.tsx` (Start/Pause/Reset buttons)<br>- Implement dynamic button text based on timer status<br>- Add button states (disabled, hover, active)<br>- Reset button appears only when timer started | [03-ui-ux-design.md](specs/03-ui-ux-design.md)<br>[04-timer-functionality.md](specs/04-timer-functionality.md) | TBD |
| 2.5 | Timer Logic - Basic | - Implement `useTimer.ts` hook<br>- Basic countdown mechanism with `setInterval`<br>- Start, pause, resume, reset functionality<br>- State transitions (idle → running → paused → completed) | [04-timer-functionality.md](specs/04-timer-functionality.md) | TBD |
| 2.6 | Timer Logic - Precision | - Add timestamp-based drift correction<br>- Implement Page Visibility API for background tab handling<br>- Track `startTimestamp`, `pauseTimestamp`, `accumulatedPausedTime`<br>- Ensure ±100ms accuracy over 60 minutes | [04-timer-functionality.md](specs/04-timer-functionality.md) | TBD |
| **Phase 3: Effects & Enhancements** | | | | |
| 3.1 | Audio Integration | - Find and download royalty-free cheering fans sound (< 200KB)<br>- Place in `src/assets/sounds/cheering-fans.mp3`<br>- Create `useAudio.ts` hook with Web Audio API<br>- Preload sound on app mount, play on timer completion | [05-audio-visual-effects.md](specs/05-audio-visual-effects.md) | TBD |
| 3.2 | Blinking Animation | - Create CSS keyframe animation (`@keyframes gentle-blink`)<br>- Apply to timer display on completion (5 iterations, 0.6s each)<br>- Add `prefers-reduced-motion` media query support<br>- Ensure frequency < 3Hz (WCAG compliance) | [05-audio-visual-effects.md](specs/05-audio-visual-effects.md) | TBD |
| 3.3 | Keyboard Shortcuts | - Add global event listener for Space key (start/pause/resume)<br>- Add Escape key handler (reset timer)<br>- Implement Arrow key support on input fields<br>- Ensure focus management and visible focus indicators | [03-ui-ux-design.md](specs/03-ui-ux-design.md)<br>[04-timer-functionality.md](specs/04-timer-functionality.md) | TBD |
| 3.4 | Document Title Updates | - Create `useDocumentTitle.ts` hook<br>- Update browser tab title based on timer status<br>- Show countdown in title when running/paused<br>- Formats: "05:23 - Zeit Timer", "⏸ 05:23 - Zeit Timer", "✅ Done!" | [04-timer-functionality.md](specs/04-timer-functionality.md) | TBD |
| 3.5 | Accessibility Enhancements | - Add ARIA labels to all interactive elements<br>- Implement screen reader announcements (live region)<br>- Verify keyboard-only navigation<br>- Test color contrast ratios (WCAG AA) | [03-ui-ux-design.md](specs/03-ui-ux-design.md) | TBD |
| **Phase 4: Testing & Quality** | | | | |
| 4.1 | Unit Tests | - Write tests for `timeFormat.ts` utility<br>- Test Zustand store actions (setTime, start, pause, reset)<br>- Test timer logic edge cases (0 seconds, pause/resume, reset)<br>- Achieve 80%+ code coverage | [04-timer-functionality.md](specs/04-timer-functionality.md) | TBD |
| 4.2 | E2E Tests | - Write Playwright test: "5-minute timer completion flow"<br>- Test pause/resume functionality<br>- Test keyboard shortcuts (Space, Escape, Arrow keys)<br>- Test preset buttons<br>- Test responsive layout (mobile, tablet, desktop) | [04-timer-functionality.md](specs/04-timer-functionality.md)<br>[03-ui-ux-design.md](specs/03-ui-ux-design.md) | TBD |
| 4.3 | Cross-Browser Testing | - Test on Chrome, Firefox, Safari, Edge<br>- Test on mobile devices (iOS Safari, Android Chrome)<br>- Verify audio playback on all browsers<br>- Document any browser-specific issues | [06-deployment-operations.md](specs/06-deployment-operations.md) | TBD |
| 4.4 | Performance Optimization | - Run Lighthouse audit, target 90+ score<br>- Optimize bundle size (< 200KB gzipped)<br>- Verify FCP < 2s, LCP < 2.5s, TTI < 3s<br>- Compress audio file if needed | [02-technical-architecture.md](specs/02-technical-architecture.md)<br>[06-deployment-operations.md](specs/06-deployment-operations.md) | TBD |
| 4.5 | Accessibility Audit | - Run axe DevTools or Lighthouse accessibility audit<br>- Verify WCAG AA compliance<br>- Test with screen reader (NVDA/VoiceOver)<br>- Fix any identified issues | [03-ui-ux-design.md](specs/03-ui-ux-design.md) | TBD |
| **Phase 5: Deployment & CI/CD** | | | | |
| 5.1 | Vercel Setup | - Create Vercel account and project<br>- Link GitHub repository<br>- Configure `vercel.json` (build command, output directory)<br>- Setup custom domain (optional) | [06-deployment-operations.md](specs/06-deployment-operations.md) | TBD |
| 5.2 | CI/CD Pipeline | - Create `.github/workflows/ci.yml`<br>- Configure jobs: lint, type-check, test, build, E2E tests<br>- Setup preview deployments for PRs<br>- Configure automatic production deployment on merge to `main` | [06-deployment-operations.md](specs/06-deployment-operations.md) | TBD |
| 5.3 | Security Configuration | - Add security headers to `vercel.json`<br>- Configure CSP headers (future)<br>- Enable Dependabot alerts on GitHub<br>- Run initial `npm audit` | [06-deployment-operations.md](specs/06-deployment-operations.md) | TBD |
| 5.4 | Documentation | - Write comprehensive `README.md` (installation, usage, development)<br>- Create `CONTRIBUTING.md` with code standards<br>- Document environment setup and NPM scripts<br>- Add inline code comments (JSDoc) | [06-deployment-operations.md](specs/06-deployment-operations.md) | TBD |
| 5.5 | Production Launch | - Final pre-launch checklist verification<br>- Deploy to production (`main` branch)<br>- Verify production URL works correctly<br>- Monitor for first 48 hours (error logs, performance) | [06-deployment-operations.md](specs/06-deployment-operations.md) | TBD |

---

**Implementation Status Legend:**
- **TBD:** To Be Done (not started)
- **In Progress:** Currently being worked on
- **Done:** Completed and tested
- **Blocked:** Waiting on dependency or decision

---

## 🎉 Ready for Development!

All specifications are complete and ready for implementation. Developers can now proceed with Phase 1.1 (Project Scaffolding) and work through the implementation plan systematically.

For any clarifications or updates needed during implementation, please update the relevant specification file and keep this `SPECS.md` overview in sync.
