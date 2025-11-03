# Timer Functionality Specification

## Purpose

Define the precise timer logic, state management, countdown mechanism, and behavioral requirements for the Zeit-Timer application.

## Timer State Machine

### States

The timer operates in four distinct states:

1. **`idle`** - Initial state, no timer running
2. **`running`** - Timer is actively counting down
3. **`paused`** - Timer is temporarily stopped, can be resumed
4. **`completed`** - Timer reached 00:00:00, celebration triggered

### State Transitions

```
                    ┌─────────┐
                    │  idle   │
                    └────┬────┘
                         │
                    setTime() + start()
                         │
                         ▼
                    ┌─────────┐
           ┌────────┤ running ├────────┐
           │        └─────────┘        │
           │                           │
        pause()                   remainingSeconds
           │                       reaches 0
           ▼                           │
      ┌─────────┐                      ▼
      │ paused  │                 ┌──────────┐
      └────┬────┘                 │completed │
           │                      └─────┬────┘
        start()                         │
           │                            │
           └────────────────┬───────────┘
                            │
                         reset()
                            │
                            ▼
                       ┌─────────┐
                       │  idle   │
                       └─────────┘
```

### State Transition Rules

| Current State | Action       | Next State  | Side Effects                                  |
|---------------|--------------|-------------|-----------------------------------------------|
| `idle`        | `start()`    | `running`   | Begin countdown interval                      |
| `running`     | `pause()`    | `paused`    | Clear interval, preserve remainingSeconds     |
| `running`     | reaches 0    | `completed` | Play sound, trigger blink animation           |
| `paused`      | `start()`    | `running`   | Resume countdown interval                     |
| `paused`      | `reset()`    | `idle`      | Restore initialSeconds, clear display         |
| `completed`   | `reset()`    | `idle`      | Stop animations, restore initialSeconds       |
| ANY           | `setTime()`  | `idle`      | Update initialSeconds and remainingSeconds    |

---

## Timer Logic Implementation

### Core Timer Properties

```typescript
interface TimerState {
  // Time values (in seconds)
  initialSeconds: number;      // Time set by user (immutable once timer starts)
  remainingSeconds: number;    // Current countdown value (mutable)
  
  // State
  status: 'idle' | 'running' | 'paused' | 'completed';
  
  // Timing metadata (for precision)
  startTimestamp: number | null;      // When timer was started (Unix timestamp)
  pauseTimestamp: number | null;      // When timer was paused
  accumulatedPausedTime: number;      // Total time spent paused (in ms)
}
```

### Time Calculation

**Converting user input to seconds:**
```typescript
function calculateSeconds(hours: number, minutes: number, seconds: number): number {
  return (hours * 3600) + (minutes * 60) + seconds;
}
```

**Converting seconds to display format:**
```typescript
function formatTime(totalSeconds: number): string {
  const hours = Math.floor(totalSeconds / 3600);
  const minutes = Math.floor((totalSeconds % 3600) / 60);
  const seconds = totalSeconds % 60;
  
  return `${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;
}
```

### Countdown Mechanism

**High-Precision Timer Implementation:**

The timer uses a combination of `setInterval` and timestamp-based drift correction to maintain accuracy.

```typescript
// Pseudo-code implementation
let intervalId: number | null = null;

function startTimer() {
  status = 'running';
  startTimestamp = Date.now();
  accumulatedPausedTime = 0;
  
  // Update every 100ms for smooth display, but only decrement seconds when needed
  intervalId = setInterval(() => {
    tick();
  }, 100);
}

function tick() {
  // Calculate actual elapsed time
  const now = Date.now();
  const elapsed = now - startTimestamp - accumulatedPausedTime;
  const elapsedSeconds = Math.floor(elapsed / 1000);
  
  // Calculate new remaining time
  const newRemaining = initialSeconds - elapsedSeconds;
  
  if (newRemaining <= 0) {
    remainingSeconds = 0;
    complete();
  } else {
    remainingSeconds = newRemaining;
  }
}

function complete() {
  status = 'completed';
  clearInterval(intervalId);
  intervalId = null;
  
  // Trigger audio and visual effects (see 05-audio-visual-effects.md)
  playCheeringSound();
  triggerBlinkAnimation();
}

function pause() {
  status = 'paused';
  pauseTimestamp = Date.now();
  clearInterval(intervalId);
  intervalId = null;
}

function resume() {
  if (pauseTimestamp) {
    const pauseDuration = Date.now() - pauseTimestamp;
    accumulatedPausedTime += pauseDuration;
    pauseTimestamp = null;
  }
  
  status = 'running';
  intervalId = setInterval(() => {
    tick();
  }, 100);
}

function reset() {
  status = 'idle';
  remainingSeconds = initialSeconds;
  startTimestamp = null;
  pauseTimestamp = null;
  accumulatedPausedTime = 0;
  
  if (intervalId) {
    clearInterval(intervalId);
    intervalId = null;
  }
}
```

### Background Tab Handling

When the browser tab becomes inactive, timers may be throttled. To maintain accuracy:

**Using Page Visibility API:**

```typescript
document.addEventListener('visibilitychange', () => {
  if (document.hidden) {
    // Tab became inactive - record timestamp
    if (status === 'running') {
      // Timer continues running in background
      // No action needed, timestamp-based calculation handles it
    }
  } else {
    // Tab became active again
    if (status === 'running') {
      // Force immediate tick to update display
      tick();
    }
  }
});
```

**Key Insight:** By storing `startTimestamp` and calculating elapsed time on each tick, the timer remains accurate even if the interval is throttled.

---

## User Input Handling

### Input Validation

**Hours Field:**
- **Range:** 0-99
- **Validation:** Non-negative integer
- **Auto-correction:** If user enters 100+, round down to 99

**Minutes Field:**
- **Range:** 0-59
- **Validation:** Non-negative integer
- **Auto-correction:** If user enters 60+, convert to hours (e.g., 75 minutes → 1 hour 15 minutes)

**Seconds Field:**
- **Range:** 0-59
- **Validation:** Non-negative integer
- **Auto-correction:** If user enters 60+, convert to minutes (e.g., 90 seconds → 1 minute 30 seconds)

**Edge Cases:**
- **Empty field:** Treat as 0
- **Non-numeric input:** Reject, show error message
- **Leading zeros:** Accept (e.g., "05" is valid)
- **Negative values:** Reject, auto-correct to 0

### Preset Button Behavior

**Preset Values:**
- **5 Min:** Sets `initialSeconds = 300` (0h 5m 0s)
- **10 Min:** Sets `initialSeconds = 600` (0h 10m 0s)
- **25 Min:** Sets `initialSeconds = 1500` (0h 25m 0s)

**Behavior:**
1. User clicks preset button
2. Input fields auto-populate: Hours=0, Minutes=[5|10|25], Seconds=0
3. Timer remains in `idle` state (does NOT auto-start)
4. "Start Timer" button becomes enabled
5. User must explicitly click "Start Timer" to begin countdown

**Alternative (Optional for V2):** Auto-start timer after preset selection, with visual confirmation (e.g., "Starting 5-minute timer...")

---

## Keyboard Shortcuts

| Key            | Action                                  | Context                        |
|----------------|-----------------------------------------|--------------------------------|
| **Space**      | Start / Pause / Resume                  | Any state (when button enabled)|
| **Escape**     | Reset timer                             | Any state                      |
| **Enter**      | Start / Pause / Resume (on button)      | When button is focused         |
| **Arrow Up**   | Increment focused input by 1            | When input field is focused    |
| **Arrow Down** | Decrement focused input by 1            | When input field is focused    |
| **Tab**        | Move to next focusable element          | Any                            |
| **Shift+Tab**  | Move to previous focusable element      | Any                            |

### Keyboard Shortcut Behavior Details

**Space Key:**
- If timer is `idle` and time > 0: Start timer
- If timer is `running`: Pause timer
- If timer is `paused`: Resume timer
- If timer is `completed`: Do nothing (or reset)

**Escape Key:**
- Always resets timer to `idle` state
- Confirmation prompt: Optional (can be added later)

**Arrow Keys on Input Fields:**
- **Up Arrow:** Increment current field by 1
- **Down Arrow:** Decrement current field by 1
- Wrapping: 
  - Minutes: 59 → 0 (or increment hours)
  - Seconds: 59 → 0 (or increment minutes)
  - Hours: 99 → 99 (cap at max value)

---

## Browser Tab Title Updates

### Dynamic Title Display

The browser tab title should display the remaining time when the timer is running or paused, providing at-a-glance status even when the tab is not visible.

**Title Format:**

| Timer State  | Tab Title Example        |
|--------------|--------------------------|
| `idle`       | "Zeit Timer"             |
| `running`    | "05:23 - Zeit Timer"     |
| `paused`     | "⏸ 05:23 - Zeit Timer"   |
| `completed`  | "✅ Done! - Zeit Timer"   |

**Implementation:**
```typescript
useEffect(() => {
  if (status === 'running') {
    document.title = `${formatTime(remainingSeconds)} - Zeit Timer`;
  } else if (status === 'paused') {
    document.title = `⏸ ${formatTime(remainingSeconds)} - Zeit Timer`;
  } else if (status === 'completed') {
    document.title = '✅ Done! - Zeit Timer';
  } else {
    document.title = 'Zeit Timer';
  }
}, [status, remainingSeconds]);
```

---

## Edge Cases & Special Scenarios

### 1. Timer Set to 00:00:00
- **Behavior:** "Start Timer" button remains disabled
- **Reason:** Cannot count down from zero
- **User Feedback:** Optional tooltip or message: "Please set a time greater than 0"

### 2. Very Long Timers (> 24 hours)
- **Support:** Yes (hours field allows up to 99)
- **Display:** Continues to show HH:MM:SS (e.g., 48:30:00 for 48.5 hours)
- **Note:** Timer precision guaranteed for up to 1 hour; longer timers may have slight drift (acceptable)

### 3. Timer Running When Page Refreshed
- **V1 Behavior:** Timer state is lost, resets to idle
- **Future Enhancement:** Use `localStorage` to persist state across refreshes

### 4. Multiple Tabs Open
- **Behavior:** Each tab runs independently
- **No Synchronization:** Timers in different tabs do not communicate
- **Future Enhancement:** SharedWorker or localStorage-based sync

### 5. System Sleep / Hibernate
- **Challenge:** JavaScript timers do not run when computer is asleep
- **V1 Behavior:** Timer pauses during sleep, resumes on wake (timestamp-based calculation handles this)
- **User Experience:** Timer will "jump" to correct time when system wakes up

### 6. Browser Throttling (Background Tab)
- **Mitigation:** Timestamp-based calculation ensures accuracy
- **Intervals may be throttled to 1000ms:** Acceptable, display updates when tab becomes active

### 7. Pausing at Exactly 00:00:00
- **Not Possible:** Timer automatically completes at 0, cannot pause
- **Behavior:** Immediately transitions to `completed` state

### 8. Resetting While Paused
- **Behavior:** Timer returns to `idle`, display shows initial time
- **Animation:** Smooth fade transition (300ms)

### 9. Changing Input While Timer is Running
- **Behavior:** Input fields are disabled when status = `running` or `paused`
- **User Must:** Reset timer first, then modify time

---

## Functional Requirements

### FR-001: Time Setting
- Users MUST be able to set time using hours, minutes, and seconds inputs
- Users MUST be able to set time using spinner controls (increment/decrement)
- Users MUST be able to set time using preset buttons (5, 10, 25 minutes)
- System MUST validate input ranges (Hours: 0-99, Minutes/Seconds: 0-59)

### FR-002: Timer Control
- Users MUST be able to start the timer
- Users MUST be able to pause the timer
- Users MUST be able to resume a paused timer
- Users MUST be able to reset the timer at any time

### FR-003: Countdown Display
- System MUST display remaining time in HH:MM:SS format
- Display MUST update every second
- Display MUST be accurate within ±100ms

### FR-004: Completion Handling
- Timer MUST stop at exactly 00:00:00
- System MUST play cheering fans sound on completion
- System MUST trigger blinking animation on completion
- Completion effects MUST be skippable/dismissable (via reset)

### FR-005: Keyboard Accessibility
- All functionality MUST be accessible via keyboard
- Space key MUST toggle start/pause
- Escape key MUST reset timer
- Arrow keys MUST adjust input values when focused

### FR-006: Background Operation
- Timer MUST continue counting down when tab is inactive
- Timer display MUST update correctly when tab becomes active again
- Browser tab title MUST show remaining time

### FR-007: Error Handling
- System MUST prevent starting timer with 00:00:00
- System MUST handle invalid input gracefully
- System MUST provide fallback if audio playback fails

---

## Non-Functional Requirements

### NFR-001: Precision
- Timer accuracy MUST be within ±100ms over 60-minute duration
- Timestamp-based calculation MUST be used to prevent drift

### NFR-002: Performance
- Timer tick operations MUST not block UI rendering
- Interval callback execution MUST complete in < 5ms

### NFR-003: Reliability
- Timer MUST continue running across tab focus changes
- State transitions MUST be atomic (no intermediate states)

### NFR-004: Usability
- Time remaining MUST be clearly visible at all times
- Button labels MUST accurately reflect current action

---

## Acceptance Criteria

### AC-001: Basic Timer Flow
- [ ] User can set timer to 5 minutes using preset button
- [ ] User can start timer by clicking "Start Timer" button
- [ ] Timer counts down from 05:00 to 00:00
- [ ] Cheering sound plays at 00:00
- [ ] Timer display blinks at completion

### AC-002: Pause/Resume
- [ ] User can pause timer mid-countdown
- [ ] Timer freezes at current value
- [ ] User can resume timer from paused state
- [ ] Timer continues from paused value (not from beginning)

### AC-003: Reset Functionality
- [ ] User can reset timer from any state
- [ ] Timer returns to initial value set by user
- [ ] Input fields become editable again after reset

### AC-004: Input Validation
- [ ] System rejects minutes > 59 with error message
- [ ] System rejects non-numeric input
- [ ] System auto-corrects out-of-range values on blur

### AC-005: Keyboard Navigation
- [ ] User can navigate all controls using Tab key
- [ ] User can start/pause timer using Space key
- [ ] User can reset timer using Escape key
- [ ] All focus states are clearly visible

### AC-006: Precision
- [ ] Timer completes 60-minute countdown within ±100ms of expected time
- [ ] Timer remains accurate when tab is in background

---

## Test Scenarios

### TS-001: Standard 5-Minute Timer
1. Click "5 Min" preset button
2. Click "Start Timer"
3. Wait 5 minutes
4. Verify timer reaches 00:00:00
5. Verify sound plays and blinking occurs

### TS-002: Pause and Resume
1. Set timer to 1 minute
2. Start timer
3. At 00:45, pause timer
4. Wait 10 seconds (timer should not change)
5. Resume timer
6. Verify timer completes at correct total time (1 minute + 10s pause = 1:10 total elapsed)

### TS-003: Background Tab Accuracy
1. Start 5-minute timer
2. Switch to different browser tab
3. Wait 2 minutes
4. Return to timer tab
5. Verify timer shows ~3 minutes remaining (not 5 minutes)

### TS-004: Input Validation
1. Enter "75" in minutes field
2. Tab to next field
3. Verify system auto-corrects to "1 hour 15 minutes"

### TS-005: Reset After Completion
1. Start and complete 10-second timer
2. Wait for completion effects (sound, blink)
3. Click reset
4. Verify timer returns to 00:10
5. Verify all effects stop

---

## Future Enhancements

### Timer Presets Customization
- Allow users to configure custom preset values
- Save presets to localStorage

### Timer History
- Log completed timers (timestamp, duration)
- Display history in sidebar or modal

### Repeat / Loop Timer
- Option to automatically restart timer after completion
- Useful for interval training

### Sound Customization
- Allow users to select from multiple completion sounds
- Upload custom sound files

### Visual Progress Indicator
- Circular progress ring around timer display
- Color changes as time decreases (green → yellow → red)

### Low Time Warning
- Visual/audio warning at 1 minute remaining (optional, user-configurable)
