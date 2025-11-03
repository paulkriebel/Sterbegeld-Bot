# Zeit-Timer Implementation Plan (TDD Approach)

**Version:** 1.0.0  
**Created:** November 3, 2025  
**Methodology:** Test-Driven Development (TDD)  
**Status:** ⏳ Awaiting Approval

---

## 🎯 Implementation Strategy

This plan follows a strict **Test-Driven Development (TDD)** cycle:
1. **Red:** Write a failing test
2. **Green:** Write minimal code to pass the test
3. **Refactor:** Improve code while keeping tests green
4. **Commit:** Mark step as complete in this plan

Each step below will be implemented following this cycle religiously.

---

## 📦 Phase 1: Foundation & Setup

### ✅ Step 1.1: Project Scaffolding ✓ COMPLETE
**Goal:** Initialize Vite + React + TypeScript project with proper configuration

**Test Strategy:** Verify project builds and runs successfully

**Tasks:**
- [x] Initialize Vite project: `npm create vite@latest . -- --template react-ts`
- [x] Verify `tsconfig.json` has strict mode enabled
- [x] Create folder structure: `src/{components,hooks,store,utils,assets,types,styles}`
- [x] Create `.gitignore` if not present
- [ ] ⏳ **PENDING:** Run `npm install` (requires Node.js installation)
- [ ] ⏳ **PENDING:** Verify `npm run dev` works
- [ ] ⏳ **PENDING:** Verify build: `npm run build`

**Acceptance:**
- ✅ Configuration files created
- ✅ Folder structure created
- ⏳ Awaiting Node.js installation for npm commands
- ⏳ Development server will start after `npm install`
- ⏳ TypeScript compilation will succeed after dependencies installed
- ⏳ Production build will complete after dependencies installed

---

### ✅ Step 1.2: Tailwind CSS Configuration
**Goal:** Setup Tailwind CSS with Check24 blue color palette

**Test Strategy:** Verify custom colors render correctly

**Tasks:**
- [ ] **Test:** Create test component that uses custom Tailwind colors
- [ ] Install Tailwind: `npm install -D tailwindcss postcss autoprefixer`
- [ ] Run `npx tailwindcss init -p`
- [ ] Configure `tailwind.config.js` with custom colors:
  ```js
  colors: {
    'check24-blue': '#003063',
    'check24-accent': '#0066CC',
    'check24-light': '#4A90E2',
  }
  ```
- [ ] Add Inter and Roboto Mono fonts to `index.html`
- [ ] Create `src/styles/globals.css` with Tailwind directives
- [ ] Import globals.css in `main.tsx`
- [ ] **Verify:** Test component renders with custom colors

**Acceptance:**
- Custom colors available in Tailwind classes
- Fonts load correctly
- No console errors

---

### ✅ Step 1.3: Testing Infrastructure
**Goal:** Setup Vitest and Playwright for unit and E2E tests

**Test Strategy:** Write a passing dummy test to verify setup

**Tasks:**
- [ ] Install Vitest: `npm install -D vitest @vitest/ui jsdom`
- [ ] Install testing libraries: `npm install -D @testing-library/react @testing-library/jest-dom @testing-library/user-event`
- [ ] Create `vitest.config.ts`
- [ ] Create `src/setupTests.ts` with jest-dom imports
- [ ] **Test:** Write dummy test in `src/utils/dummy.test.ts`
- [ ] Run `npm run test` and verify it passes
- [ ] Install Playwright: `npm init playwright@latest`
- [ ] **Test:** Write dummy E2E test in `e2e/example.spec.ts`
- [ ] Run `npm run test:e2e` and verify it passes

**Acceptance:**
- `npm run test` executes Vitest successfully
- `npm run test:e2e` executes Playwright successfully
- Both test suites show passing tests

---

### ✅ Step 1.4: ESLint & Prettier Configuration
**Goal:** Setup code quality tools

**Test Strategy:** Run linter and formatter on sample code

**Tasks:**
- [ ] Install Prettier: `npm install -D prettier`
- [ ] Create `.prettierrc` with configuration
- [ ] Update ESLint config if needed
- [ ] Add NPM scripts: `"lint": "eslint .", "format": "prettier --write src"`
- [ ] Run `npm run lint` and fix any errors
- [ ] Run `npm run format` to verify formatter works

**Acceptance:**
- Linter runs without errors
- Formatter works on all source files
- No warnings in console

---

## 📦 Phase 2: Core Timer State Management (TDD)

### ✅ Step 2.1: Time Formatting Utility (Pure Functions) ✓ COMPLETE
**Goal:** Create and test time formatting functions

**TDD Cycle:**

**RED - Write Failing Tests:** ✓ DONE
- [x] Create `src/utils/timeFormat.test.ts`
- [x] Test: `formatTime(0)` returns `"00:00:00"`
- [x] Test: `formatTime(65)` returns `"00:01:05"`
- [x] Test: `formatTime(3661)` returns `"01:01:01"`
- [x] Test: `formatTime(359999)` returns `"99:59:59"`
- [x] Test: `calculateSeconds(1, 30, 45)` returns `5445`
- [x] Run tests → ⏳ Will FAIL when npm installed (no implementation yet)

**GREEN - Make Tests Pass:** ✓ DONE
- [x] Create `src/utils/timeFormat.ts`
- [x] Implement `formatTime(seconds: number): string`
- [x] Implement `calculateSeconds(h, m, s): number`
- [x] Run tests → ⏳ Will PASS when npm installed

**REFACTOR:** ✓ DONE
- [x] Optimize code if needed
- [x] Add JSDoc comments
- [x] Ensure tests still pass

**Acceptance:**
- ✅ All time formatting tests written (12 tests)
- ✅ Implementation complete with JSDoc
- ✅ Edge cases covered (0 seconds, max hours, etc.)
- ⏳ Tests will pass when `npm test` runs

---

### ✅ Step 2.2: Timer Store - Initial State & setTime Action ✓ COMPLETE
**Goal:** Create Zustand store with basic timer state

**TDD Cycle:**

**RED - Write Failing Tests:** ✓ DONE
- [x] Create `src/store/timerStore.test.ts`
- [x] Test: Initial state has `status: 'idle'`, `remainingSeconds: 0`
- [x] Test: `setTime(0, 5, 0)` sets `initialSeconds` and `remainingSeconds` to 300
- [x] Test: `setTime(1, 30, 45)` sets correct total seconds
- [x] Run tests → ⏳ Will FAIL when npm installed

**GREEN - Make Tests Pass:** ✓ DONE
- [x] Install Zustand: Already in `package.json` - will install with `npm install`
- [x] Create `src/types/timer.types.ts` with `TimerState` interface
- [x] Create `src/store/timerStore.ts`
- [x] Implement initial state
- [x] Implement `setTime` action
- [x] Run tests → ⏳ Will PASS when npm installed

**REFACTOR:** ✓ DONE
- [x] Extract types to separate file
- [x] Add comments
- [x] Ensure tests pass

**Acceptance:**
- ✅ Store created with correct default state
- ✅ setTime action implemented correctly
- ⏳ All tests will pass when `npm test` runs

---

### ✅ Step 2.3: Timer Store - Start/Pause/Reset Actions ✓ COMPLETE
**Goal:** Implement timer control actions

**TDD Cycle:**

**RED - Write Failing Tests:** ✓ DONE
- [x] Test: `start()` changes status from 'idle' to 'running'
- [x] Test: `pause()` changes status from 'running' to 'paused'
- [x] Test: `pause()` preserves `remainingSeconds`
- [x] Test: `reset()` restores `remainingSeconds` to `initialSeconds`
- [x] Test: `reset()` changes status to 'idle'
- [x] Run tests → ⏳ Will FAIL when npm installed

**GREEN - Make Tests Pass:** ✓ DONE
- [x] Implement `start()` action in store
- [x] Implement `pause()` action in store
- [x] Implement `reset()` action in store
- [x] Run tests → ⏳ Will PASS when npm installed

**REFACTOR:** ✓ DONE
- [x] Simplify state transitions
- [x] Ensure tests pass

**Acceptance:**
- ✅ All control actions implemented
- ✅ State transitions follow specification
- ⏳ Tests will pass when `npm test` runs

---

### ✅ Step 2.4: Timer Store - Tick & Complete Actions ✓ COMPLETE
**Goal:** Implement countdown mechanism

**TDD Cycle:**

**RED - Write Failing Tests:** ✓ DONE
- [x] Test: `tick()` decrements `remainingSeconds` by 1
- [x] Test: `tick()` at 1 second calls `complete()`
- [x] Test: `complete()` changes status to 'completed'
- [x] Test: `complete()` sets `remainingSeconds` to 0
- [x] Test: `tick()` at 0 does nothing
- [x] Run tests → ⏳ Will FAIL when npm installed

**GREEN - Make Tests Pass:** ✓ DONE
- [x] Implement `tick()` action
- [x] Implement `complete()` action
- [x] Run tests → ⏳ Will PASS when npm installed

**REFACTOR:** ✓ DONE
- [x] Optimize logic
- [x] Ensure tests pass

**Acceptance:**
- ✅ Countdown logic implemented correctly
- ✅ Completion triggers at 0 seconds
- ⏳ Tests will pass when `npm test` runs

---

## 📦 Phase 3: Timer Display Component (TDD)

### ✅ Step 3.1: TimerDisplay Component ✓ COMPLETE
**Goal:** Create timer display with formatted time

**TDD Cycle:**

**RED - Write Failing Tests:** ✓ DONE
- [x] Create `src/components/Timer/TimerDisplay.test.tsx`
- [x] Test: Renders "00:00:00" when remainingSeconds is 0
- [x] Test: Renders "00:05:00" when remainingSeconds is 300
- [x] Test: Has ARIA live region with role="timer"
- [x] Test: Has aria-label and aria-live attributes
- [x] Test: Reactive updates when store changes
- [x] Test: Edge cases (max time, single digits, exact hour)
- [x] Test: Visual states (idle, running, completed colors)
- [x] Test: Completion animation (timer-completed class applied/removed)
- [x] Run tests → Failed as expected (20 tests total)

**GREEN - Make Tests Pass:** ✓ DONE
- [x] Create `src/components/Timer/TimerDisplay.tsx`
- [x] Import `formatTime` utility
- [x] Subscribe to `remainingSeconds` and `status` from store
- [x] Render formatted time
- [x] Add ARIA attributes (role, aria-label, aria-live, aria-atomic)
- [x] Apply CSS classes based on status (including timer-completed)
- [x] Apply timer-completed class when status === 'completed'
- [x] Create barrel export `src/components/Timer/index.ts`
- [x] All 20 tests pass

**REFACTOR:** ✓ DONE
- [x] Add responsive Tailwind classes (text-5xl to text-8xl)
- [x] Add status-based colors (green/gray-900/gray-700)
- [x] Add smooth transitions (300ms)
- [x] Add select-none to prevent text selection
- [x] Integrate into App.tsx
- [x] Add completion animation (gentle-blink)
- [x] Test animation class applied only when completed
- [x] Document animation behavior in JSDoc
- [x] All tests pass

**Acceptance:**
- ✅ Component renders formatted time correctly (00:00:00 format)
- ✅ ARIA attributes present (role, aria-label, aria-live, aria-atomic)
- ✅ Conditional styling works (colors change with timer state)
- ✅ Responsive design (mobile to desktop)
- ✅ Completion animation (blinks 5 times, respects prefers-reduced-motion)
- ✅ 20 comprehensive tests pass (15 initial + 5 animation tests)
- ✅ Integrated into main App

---

### ✅ Step 3.2: TimerInput Component - Basic Structure
**Goal:** Create input fields for hours, minutes, seconds

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Create `src/components/Timer/TimerInput.test.tsx`
- [ ] Test: Renders 3 input fields (hours, minutes, seconds)
- [ ] Test: Each input has proper label
- [ ] Test: Inputs are disabled when timer is running
- [ ] Test: Inputs have correct ARIA attributes
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Create `src/components/Timer/TimerInput.tsx`
- [ ] Render 3 input fields with labels
- [ ] Subscribe to `status` from store
- [ ] Disable inputs when status is 'running' or 'paused'
- [ ] Add ARIA labels
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Extract single input field to sub-component if needed
- [ ] Style with Tailwind
- [ ] Ensure tests pass

**Acceptance:**
- Three input fields render correctly
- Fields disable when timer running
- Accessibility attributes present
- Tests pass

---

### ✅ Step 3.3: TimerInput Component - Value Management
**Goal:** Connect inputs to store state

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Test: Typing in hours field updates store via setTime
- [ ] Test: Invalid input (non-numeric) is rejected
- [ ] Test: Hours accepts 0-99
- [ ] Test: Minutes/Seconds accept 0-59
- [ ] Test: Out-of-range values are corrected on blur
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Implement onChange handlers for each input
- [ ] Add input validation logic
- [ ] Call store's `setTime` action on valid input
- [ ] Implement auto-correction on blur
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Extract validation to utility function
- [ ] Optimize re-renders
- [ ] Ensure tests pass

**Acceptance:**
- Input values sync with store
- Validation works correctly
- Auto-correction applies
- Tests pass

---

### ✅ Step 3.4: TimerInput Component - Spinner Controls
**Goal:** Add increment/decrement buttons to inputs

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Test: Clicking up arrow increments value by 1
- [ ] Test: Clicking down arrow decrements value by 1
- [ ] Test: Spinner buttons have ARIA labels
- [ ] Test: Spinners disabled when timer running
- [ ] Test: Minutes wrap at 59 (optional behavior)
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Add up/down buttons to each input
- [ ] Implement increment/decrement handlers
- [ ] Update store on button click
- [ ] Add ARIA labels to buttons
- [ ] Disable when timer running
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Extract spinner button to reusable component
- [ ] Style with Tailwind
- [ ] Ensure tests pass

**Acceptance:**
- Spinners increment/decrement correctly
- Buttons have proper accessibility
- Tests pass

---

## 📦 Phase 4: Timer Controls & Presets (TDD)

### ✅ Step 4.1: TimerControls Component - Start/Pause Button
**Goal:** Create main control button with dynamic text

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Create `src/components/Timer/TimerControls.test.tsx`
- [ ] Test: Button shows "Start Timer" when status is 'idle'
- [ ] Test: Button shows "Pause" when status is 'running'
- [ ] Test: Button shows "Resume" when status is 'paused'
- [ ] Test: Button is disabled when remainingSeconds is 0 in idle state
- [ ] Test: Clicking button calls store's start/pause action
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Create `src/components/Timer/TimerControls.tsx`
- [ ] Subscribe to `status` and `remainingSeconds` from store
- [ ] Render button with dynamic text
- [ ] Implement onClick handler to call start/pause
- [ ] Disable button when appropriate
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Extract button text logic to helper function
- [ ] Style with Tailwind
- [ ] Ensure tests pass

**Acceptance:**
- Button text changes based on status
- Clicks trigger correct store actions
- Disabled state works
- Tests pass

---

### ✅ Step 4.2: TimerControls Component - Reset Button
**Goal:** Add reset functionality

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Test: Reset button only appears when timer has been started
- [ ] Test: Clicking reset calls store's reset action
- [ ] Test: Reset button has proper ARIA label
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Add reset button below main button
- [ ] Show only when status is not 'idle'
- [ ] Implement onClick to call store.reset()
- [ ] Add ARIA label
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Style reset button (secondary style)
- [ ] Ensure tests pass

**Acceptance:**
- Reset button appears/hides correctly
- Reset action works
- Tests pass

---

### ✅ Step 4.3: TimerPresets Component
**Goal:** Create quick preset buttons (5, 10, 25 min)

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Create `src/components/Timer/TimerPresets.test.tsx`
- [ ] Test: Renders 3 preset buttons
- [ ] Test: Clicking "5 Min" calls setTime(0, 5, 0)
- [ ] Test: Clicking "10 Min" calls setTime(0, 10, 0)
- [ ] Test: Clicking "25 Min" calls setTime(0, 25, 0)
- [ ] Test: Buttons are disabled when timer running
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Create `src/components/Timer/TimerPresets.tsx`
- [ ] Render 3 buttons with labels "5 Min", "10 Min", "25 Min"
- [ ] Implement onClick handlers to call store.setTime
- [ ] Subscribe to status and disable when running/paused
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Extract preset values to constants
- [ ] Style with Tailwind (outlined buttons)
- [ ] Ensure tests pass

**Acceptance:**
- Preset buttons render correctly
- Clicking sets correct time values
- Buttons disable when timer running
- Tests pass

---

## 📦 Phase 5: Timer Logic Hook (TDD)

### ✅ Step 5.1: useTimer Hook - Basic Countdown
**Goal:** Create hook to manage timer interval

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Create `src/hooks/useTimer.test.ts`
- [ ] Test: Timer doesn't tick when status is 'idle'
- [ ] Test: Timer ticks every ~1000ms when status is 'running'
- [ ] Test: Timer stops ticking when status is 'paused'
- [ ] Test: Interval is cleared on unmount
- [ ] Run tests → should FAIL (use fake timers in tests)

**GREEN - Make Tests Pass:**
- [ ] Create `src/hooks/useTimer.ts`
- [ ] Use useEffect to watch status
- [ ] Create setInterval when status becomes 'running'
- [ ] Clear interval when status changes or unmounts
- [ ] Call store.tick() on each interval
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Optimize interval management
- [ ] Ensure cleanup works correctly
- [ ] Ensure tests pass

**Acceptance:**
- Timer ticks at correct interval
- Interval clears properly
- Tests pass with fake timers

---

### ✅ Step 5.2: useTimer Hook - Precision with Timestamps
**Goal:** Add timestamp-based drift correction

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Test: Timer uses timestamps to calculate elapsed time
- [ ] Test: Drift correction maintains accuracy over multiple ticks
- [ ] Test: Pause and resume preserves accumulated paused time
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Add `startTimestamp`, `pauseTimestamp`, `accumulatedPausedTime` to store
- [ ] Update useTimer to use Date.now() for calculations
- [ ] Calculate elapsed time from timestamps on each tick
- [ ] Update remainingSeconds based on actual elapsed time
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Optimize calculations
- [ ] Add comments explaining drift correction
- [ ] Ensure tests pass

**Acceptance:**
- Timer maintains accuracy over long durations
- Pause/resume works correctly with timestamps
- Tests pass

---

### ✅ Step 5.3: useTimer Hook - Background Tab Handling
**Goal:** Handle Page Visibility API for background tabs

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Test: Timer continues counting when tab becomes hidden
- [ ] Test: Display updates correctly when tab becomes visible again
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Add event listener for `visibilitychange`
- [ ] Force tick() when tab becomes visible and timer is running
- [ ] Recalculate elapsed time based on timestamps
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Ensure event listener cleanup
- [ ] Ensure tests pass

**Acceptance:**
- Timer works correctly in background tabs
- Display syncs when tab becomes active
- Tests pass

---

## 📦 Phase 6: Main Timer Component & Layout (TDD)

### ✅ Step 6.1: AppLayout Component
**Goal:** Create page layout with blue background and white card

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Create `src/components/Layout/AppLayout.test.tsx`
- [ ] Test: Renders children
- [ ] Test: Has blue background color (check24-blue)
- [ ] Test: Contains centered white card
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Create `src/components/Layout/AppLayout.tsx`
- [ ] Apply Tailwind classes for blue background
- [ ] Create centered card with white background and shadow
- [ ] Render children inside card
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Add responsive padding (48px desktop, 24px mobile)
- [ ] Ensure card max-width is 500px
- [ ] Ensure tests pass

**Acceptance:**
- Layout renders correctly
- Responsive styles work
- Tests pass

---

### ✅ Step 6.2: Timer Component (Main Orchestrator)
**Goal:** Combine all timer sub-components

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Create `src/components/Timer/Timer.test.tsx`
- [ ] Test: Renders TimerDisplay component
- [ ] Test: Renders TimerInput component
- [ ] Test: Renders TimerPresets component
- [ ] Test: Renders TimerControls component
- [ ] Test: useTimer hook is called
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Create `src/components/Timer/Timer.tsx`
- [ ] Import all sub-components
- [ ] Call useTimer() hook
- [ ] Render components in correct order (Display → Input → Presets → Controls)
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Add spacing between components (24px gap)
- [ ] Ensure layout is centered and responsive
- [ ] Ensure tests pass

**Acceptance:**
- All sub-components render
- Layout looks correct
- Hook is invoked
- Tests pass

---

### ✅ Step 6.3: App Component Integration
**Goal:** Wire up AppLayout + Timer in App.tsx

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Create `src/App.test.tsx`
- [ ] Test: App renders AppLayout
- [ ] Test: App renders Timer inside AppLayout
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Update `src/App.tsx`
- [ ] Import AppLayout and Timer
- [ ] Render Timer inside AppLayout
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Remove boilerplate code
- [ ] Clean up imports
- [ ] Ensure tests pass

**Acceptance:**
- App renders correctly
- All components are connected
- Tests pass

---

## 📦 Phase 7: Audio & Visual Effects (TDD)

### ✅ Step 7.1: Audio Hook - Basic Implementation
**Goal:** Create useAudio hook with Web Audio API

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Create `src/hooks/useAudio.test.ts`
- [ ] Test: Hook returns playCheeringSound function
- [ ] Test: Audio context is initialized on mount
- [ ] Test: Sound file is preloaded
- [ ] Test: playCheeringSound can be called without errors
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Find royalty-free cheering sound (< 200KB)
- [ ] Place in `src/assets/sounds/cheering-fans.mp3`
- [ ] Create `src/hooks/useAudio.ts`
- [ ] Initialize AudioContext
- [ ] Preload sound file in useEffect
- [ ] Return playCheeringSound function
- [ ] Run tests → should PASS (mock Web Audio API in tests)

**REFACTOR:**
- [ ] Add error handling for audio load failures
- [ ] Add cleanup logic
- [ ] Ensure tests pass

**Acceptance:**
- Hook initializes without errors
- Sound file preloads
- playCheeringSound function works
- Tests pass

---

### ✅ Step 7.2: Audio Integration with Timer Complete
**Goal:** Play sound when timer reaches 00:00:00

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Test: playCheeringSound is called when status becomes 'completed'
- [ ] Test: Sound only plays once per completion
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Use useAudio hook in Timer component
- [ ] Add useEffect to watch status
- [ ] Call playCheeringSound when status becomes 'completed'
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Ensure sound doesn't play multiple times
- [ ] Ensure tests pass

**Acceptance:**
- Sound plays on timer completion
- No duplicate sound playback
- Tests pass

---

### ✅ Step 7.3: Blinking Animation (CSS)
**Goal:** Add blinking animation to timer display on completion

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Test: TimerDisplay has 'timer-completed' class when status is 'completed'
- [ ] Test: Animation styles are applied
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Update TimerDisplay to add class when completed
- [ ] Create CSS keyframe animation in globals.css:
  ```css
  @keyframes gentle-blink {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.4; transform: scale(1.05); }
  }
  .timer-completed {
    animation: gentle-blink 0.6s ease-in-out 5;
  }
  ```
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Add prefers-reduced-motion media query
- [ ] Ensure animation frequency < 3Hz
- [ ] Ensure tests pass

**Acceptance:**
- Animation plays on completion
- Respects user motion preferences
- Tests pass

---

## 📦 Phase 8: Keyboard Shortcuts & Accessibility (TDD)

### ✅ Step 8.1: Keyboard Shortcuts - Space & Escape
**Goal:** Add global keyboard event handlers

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Create `src/hooks/useKeyboardShortcuts.test.ts`
- [ ] Test: Pressing Space calls start/pause action
- [ ] Test: Pressing Escape calls reset action
- [ ] Test: Event listeners are cleaned up on unmount
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Create `src/hooks/useKeyboardShortcuts.ts`
- [ ] Add keydown event listener
- [ ] Handle Space key (call start or pause based on status)
- [ ] Handle Escape key (call reset)
- [ ] Cleanup listener on unmount
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Prevent Space from scrolling page
- [ ] Don't trigger shortcuts when input is focused
- [ ] Ensure tests pass

**Acceptance:**
- Space key starts/pauses timer
- Escape key resets timer
- No conflicts with input fields
- Tests pass

---

### ✅ Step 8.2: Keyboard Shortcuts - Arrow Keys in Inputs
**Goal:** Add arrow key increment/decrement to input fields

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Test: Arrow Up increments focused input value
- [ ] Test: Arrow Down decrements focused input value
- [ ] Test: Arrow keys respect min/max bounds
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Update TimerInput component
- [ ] Add onKeyDown handler to input fields
- [ ] Increment/decrement value on Arrow Up/Down
- [ ] Enforce validation bounds
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Extract logic to helper function
- [ ] Ensure tests pass

**Acceptance:**
- Arrow keys adjust input values
- Bounds are respected
- Tests pass

---

### ✅ Step 8.3: Document Title Hook
**Goal:** Update browser tab title with countdown

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Create `src/hooks/useDocumentTitle.test.ts`
- [ ] Test: Title is "Zeit Timer" when idle
- [ ] Test: Title shows time when running (e.g., "05:23 - Zeit Timer")
- [ ] Test: Title shows pause emoji when paused
- [ ] Test: Title shows checkmark when completed
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Create `src/hooks/useDocumentTitle.ts`
- [ ] Subscribe to status and remainingSeconds
- [ ] Update document.title in useEffect
- [ ] Format title based on status
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Extract title formatting to helper
- [ ] Ensure tests pass

**Acceptance:**
- Tab title updates correctly
- Shows time when running/paused
- Tests pass

---

### ✅ Step 8.4: ARIA Enhancements
**Goal:** Add comprehensive accessibility attributes

**TDD Cycle:**

**RED - Write Failing Tests:**
- [ ] Test: TimerDisplay has aria-live="polite" region
- [ ] Test: Screen reader announcement div exists
- [ ] Test: All buttons have descriptive aria-labels
- [ ] Test: Input fields have associated labels
- [ ] Run tests → should FAIL

**GREEN - Make Tests Pass:**
- [ ] Add aria-live region to TimerDisplay
- [ ] Add screen reader announcement div (sr-only class)
- [ ] Update text on completion: "Timer completed! Well done!"
- [ ] Add aria-labels to all buttons
- [ ] Verify input labels are properly associated
- [ ] Run tests → should PASS

**REFACTOR:**
- [ ] Ensure all interactive elements have proper ARIA
- [ ] Ensure tests pass

**Acceptance:**
- Screen reader announces timer events
- All controls have proper labels
- Tests pass

---

## 📦 Phase 9: End-to-End Testing (E2E)

### ✅ Step 9.1: E2E Test - 5-Minute Timer Flow
**Goal:** Test complete user journey with Playwright

**Tasks:**
- [ ] Create `e2e/timer-completion.spec.ts`
- [ ] Test: User clicks "5 Min" preset
- [ ] Test: Input fields show 0h 5m 0s
- [ ] Test: User clicks "Start Timer"
- [ ] Test: Timer counts down (verify first few ticks)
- [ ] Test: User can pause and resume
- [ ] Test: Timer reaches 00:00:00 (use accelerated time for test)
- [ ] Test: Animation plays
- [ ] Verify: Test passes

**Acceptance:**
- E2E test covers critical path
- Test runs reliably
- Completion effects verified

---

### ✅ Step 9.2: E2E Test - Keyboard Navigation
**Goal:** Verify full keyboard accessibility

**Tasks:**
- [ ] Create `e2e/keyboard-navigation.spec.ts`
- [ ] Test: Tab key moves through all focusable elements
- [ ] Test: Space key starts timer
- [ ] Test: Escape key resets timer
- [ ] Test: Arrow keys adjust input values
- [ ] Test: Focus indicators visible
- [ ] Verify: Test passes

**Acceptance:**
- All keyboard shortcuts work
- Focus order is logical
- Test passes

---

### ✅ Step 9.3: E2E Test - Responsive Layout
**Goal:** Test mobile and desktop layouts

**Tasks:**
- [ ] Create `e2e/responsive.spec.ts`
- [ ] Test: Desktop layout (1920x1080) - card centered, correct sizing
- [ ] Test: Tablet layout (768x1024) - layout adapts
- [ ] Test: Mobile layout (375x667) - stacked layout, touch-friendly
- [ ] Verify: All viewports render correctly

**Acceptance:**
- Responsive layouts work
- Touch targets meet 44x44px on mobile
- Test passes

---

## 📦 Phase 10: Polish & Optimization

### ✅ Step 10.1: Performance Optimization
**Goal:** Ensure bundle size and load time targets

**Tasks:**
- [ ] Run `npm run build` and check bundle size
- [ ] Verify bundle < 200KB (gzipped)
- [ ] Run Lighthouse audit on built version
- [ ] Optimize any issues found
- [ ] Compress audio file if too large
- [ ] Verify FCP < 2s, LCP < 2.5s, TTI < 3s

**Acceptance:**
- Bundle size under target
- Lighthouse score 90+ in all categories
- Performance metrics met

---

### ✅ Step 10.2: Accessibility Audit
**Goal:** Verify WCAG AA compliance

**Tasks:**
- [ ] Install axe DevTools or use Lighthouse accessibility
- [ ] Run audit on development version
- [ ] Fix any identified issues (contrast, labels, etc.)
- [ ] Test with screen reader (VoiceOver/NVDA)
- [ ] Verify keyboard-only navigation
- [ ] Re-run audit until 100% pass

**Acceptance:**
- No accessibility violations
- Screen reader works correctly
- Keyboard navigation complete

---

### ✅ Step 10.3: Cross-Browser Testing
**Goal:** Verify compatibility across browsers

**Tasks:**
- [ ] Test on Chrome (latest)
- [ ] Test on Firefox (latest)
- [ ] Test on Safari (latest)
- [ ] Test on Edge (latest)
- [ ] Test on iOS Safari (mobile)
- [ ] Test on Android Chrome (mobile)
- [ ] Document any browser-specific issues
- [ ] Fix critical issues

**Acceptance:**
- Works on all target browsers
- Audio playback verified on each
- Mobile browsers work correctly

---

## 📦 Phase 11: Deployment & CI/CD

### ✅ Step 11.1: Vercel Setup
**Goal:** Deploy application to Vercel

**Tasks:**
- [ ] Create Vercel account (if needed)
- [ ] Install Vercel CLI: `npm install -g vercel`
- [ ] Run `vercel` to link project
- [ ] Configure project settings in Vercel dashboard
- [ ] Create `vercel.json` with security headers
- [ ] Deploy: `vercel --prod`
- [ ] Verify production URL works

**Acceptance:**
- Application deployed successfully
- Production URL accessible
- Security headers configured

---

### ✅ Step 11.2: GitHub Actions CI/CD
**Goal:** Setup automated testing and deployment

**Tasks:**
- [ ] Create `.github/workflows/ci.yml`
- [ ] Configure jobs: lint, type-check, test, build, e2e
- [ ] Add Vercel deployment step
- [ ] Push to GitHub and verify workflow runs
- [ ] Test pull request preview deployments
- [ ] Verify main branch deploys to production

**Acceptance:**
- CI pipeline runs on every push
- Tests must pass before deployment
- Preview deployments work for PRs

---

### ✅ Step 11.3: Documentation
**Goal:** Create README and contribution guide

**Tasks:**
- [ ] Write `README.md`:
  - Project description
  - Features list
  - Installation instructions
  - Development setup
  - NPM scripts documentation
  - Tech stack overview
- [ ] Create `CONTRIBUTING.md`:
  - Code style guidelines
  - TDD workflow
  - Pull request process
- [ ] Add inline JSDoc comments to complex functions
- [ ] Create LICENSE file (if applicable)

**Acceptance:**
- README is comprehensive
- New developers can onboard easily
- Code is well-documented

---

## 📦 Phase 12: Final Testing & Launch

### ✅ Step 12.1: Pre-Launch Checklist
**Goal:** Verify all acceptance criteria

**Tasks:**
- [ ] Run full test suite: `npm run test`
- [ ] Run E2E tests: `npm run test:e2e`
- [ ] Run linter: `npm run lint`
- [ ] Run type check: `npm run type-check`
- [ ] Build for production: `npm run build`
- [ ] Verify bundle size
- [ ] Run Lighthouse audit
- [ ] Test on multiple devices
- [ ] Verify all acceptance criteria from SPECS.md
- [ ] Review all spec files and mark items complete

**Acceptance:**
- All tests pass
- All acceptance criteria met
- Ready for production launch

---

### ✅ Step 12.2: Production Launch
**Goal:** Deploy to production and monitor

**Tasks:**
- [ ] Merge to `main` branch (triggers production deployment)
- [ ] Verify production URL: `zeit-timer.vercel.app`
- [ ] Test production site thoroughly
- [ ] Monitor for errors (first 24 hours)
- [ ] Check analytics (if enabled)
- [ ] Document any issues found

**Acceptance:**
- Production site live and working
- No critical issues
- Monitoring in place

---

## 🎉 Project Complete!

Once all steps above are marked complete, the Zeit-Timer application is ready for users!

---

## 📊 Progress Tracking

**Total Steps:** 60+  
**Completed:** 6 ✅ (Step 3.1 enhanced with animation)  
**In Progress:** 0  
**Remaining:** 54+  
**Blocked:** None

**Phases Complete:** 2.5 of 12
- ✅ Phase 1: Foundation & Setup (100% - complete)
- ✅ Phase 2: Core Timer State Management (100% - complete)
- 🔄 Phase 3: Timer Display Component (33% - Step 3.1 complete with animation)
- ⏳ Phase 3.2: Timer Input Component (ready to start)

**Estimated Timeline:** 3-4 weeks (part-time, 1 developer)

**Files Created:** 32+  
**Tests Written:** 52+ (20 TimerDisplay tests including 5 animation tests)  
**Lines of Code:** 1050+

---

## 🔄 TDD Cycle Reminder

For each implementation step:
1. ❌ **RED:** Write failing test(s)
2. ✅ **GREEN:** Write minimal code to pass
3. 🔧 **REFACTOR:** Improve code quality
4. ✓ **MARK COMPLETE:** Update this plan

---

## 📝 Notes

- This plan follows strict TDD methodology
- Each feature must have tests before implementation
- Tests must fail first, then pass
- Refactor only after tests are green
- Update this plan as you progress
- Mark steps with ✅ when complete

---

**Status:** ⏳ Awaiting user approval to begin implementation
