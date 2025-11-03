# Audio & Visual Effects Specification

## Purpose

Define the audio and visual celebration effects that trigger when the timer reaches 00:00:00, providing positive reinforcement and clear completion feedback.

## Completion Effects Overview

When the timer completes (reaches 00:00:00), two primary effects occur:

1. **Audio Effect:** Cheering fans sound plays once
2. **Visual Effect:** Timer display blinks subtly (light blinking effect)

---

## Audio Effect Specification

### Sound Selection

**Sound Type:** Cheering Fans / Stadium Crowd Cheering

**Requirements:**
- **Duration:** 2-5 seconds
- **Format:** MP3 (broad compatibility) or OGG (fallback)
- **File Size:** < 200KB (for fast loading)
- **Volume:** Medium-loud (comfortable, not jarring)
- **Quality:** Clear, high-quality recording (no distortion)

**Recommended Sources:**
- [Freesound.org](https://freesound.org) - Search "crowd cheering" or "fans applause"
- [Zapsplat](https://www.zapsplat.com) - Free sound effects library
- Custom recording (stadium/sports event)

**Example Sound:**
- Path: `src/assets/sounds/cheering-fans.mp3`
- License: Must be royalty-free or Creative Commons

---

### Audio Implementation

**Technical Approach: Web Audio API**

The Web Audio API provides better control, lower latency, and more reliable playback than HTML5 `<audio>` elements.

**Implementation Pseudo-code:**

```typescript
// Audio context and buffer
let audioContext: AudioContext | null = null;
let cheeringSoundBuffer: AudioBuffer | null = null;

// Initialize audio context (must be called after user interaction)
function initAudio() {
  if (!audioContext) {
    audioContext = new (window.AudioContext || window.webkitAudioContext)();
  }
}

// Preload sound file
async function preloadSound() {
  initAudio();
  
  try {
    const response = await fetch('/assets/sounds/cheering-fans.mp3');
    const arrayBuffer = await response.arrayBuffer();
    cheeringSoundBuffer = await audioContext!.decodeAudioData(arrayBuffer);
  } catch (error) {
    console.error('Failed to load cheering sound:', error);
    // Fallback: visual-only celebration
  }
}

// Play sound
function playCheeringSound() {
  if (!audioContext || !cheeringSoundBuffer) {
    console.warn('Audio not initialized or sound not loaded');
    return;
  }
  
  // Create source node
  const source = audioContext.createBufferSource();
  source.buffer = cheeringSoundBuffer;
  
  // Create gain node for volume control
  const gainNode = audioContext.createGain();
  gainNode.gain.value = 0.7; // 70% volume
  
  // Connect nodes: source → gain → destination (speakers)
  source.connect(gainNode);
  gainNode.connect(audioContext.destination);
  
  // Play sound
  source.start(0);
}

// Hook to manage audio lifecycle
function useAudio() {
  useEffect(() => {
    // Preload sound on component mount
    preloadSound();
    
    return () => {
      // Cleanup: close audio context on unmount
      if (audioContext && audioContext.state !== 'closed') {
        audioContext.close();
      }
    };
  }, []);
  
  return { playCheeringSound };
}
```

---

### Audio Behavior

**Playback Trigger:**
- Sound plays **once** when timer reaches exactly 00:00:00
- Triggered by `complete()` function in timer state management

**Volume:**
- Default: 70% of max volume
- Adjustable via gain node (future enhancement: user-configurable volume)

**Repetition:**
- Sound plays **once only** per timer completion
- Does NOT loop or repeat
- If user resets and completes timer again, sound plays again

**User Control (Future Enhancement):**
- Mute button to disable sound
- Volume slider
- Sound selection dropdown

---

### Audio Fallback & Error Handling

**Browser Autoplay Restrictions:**
- Many browsers block audio playback until user interacts with page
- **Solution:** Initialize audio context on first button click (e.g., "Start Timer")

**Fallback Strategy:**

```typescript
function playCheeringSound() {
  try {
    if (!audioContext || !cheeringSoundBuffer) {
      throw new Error('Audio not available');
    }
    
    // Resume audio context if suspended (browser autoplay policy)
    if (audioContext.state === 'suspended') {
      audioContext.resume();
    }
    
    const source = audioContext.createBufferSource();
    source.buffer = cheeringSoundBuffer;
    source.connect(audioContext.destination);
    source.start(0);
    
  } catch (error) {
    console.warn('Audio playback failed, using visual-only feedback:', error);
    // Visual blinking still occurs (graceful degradation)
  }
}
```

**Error Scenarios:**
1. **Sound file fails to load:** Continue with visual-only celebration
2. **AudioContext not supported:** Visual-only fallback
3. **Browser blocks playback:** Show optional message: "Click to enable sound"

---

## Visual Effect Specification

### Blinking Animation

**Effect Type:** Subtle blinking of timer display

**Visual Design:**
- Timer display (`00:00:00`) blinks/pulses gently
- **Not aggressive** - should be celebratory, not alarming
- Frequency: **Max 3Hz** (3 blinks per second) to comply with WCAG seizure prevention guidelines

**Recommended Implementation:** Opacity-based fade animation

---

### CSS Animation Implementation

**Keyframe Animation:**

```css
@keyframes gentle-blink {
  0%, 100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.4;
    transform: scale(1.05);
  }
}

.timer-completed {
  animation: gentle-blink 0.6s ease-in-out 5;
  /* 
    - 0.6s duration = 1.67Hz frequency (safe, < 3Hz)
    - ease-in-out for smooth transition
    - 5 iterations (3 seconds total)
  */
}
```

**Alternative: Pulse + Color Change:**

```css
@keyframes celebration-pulse {
  0% {
    opacity: 1;
    transform: scale(1);
    color: #111827; /* Dark gray */
  }
  50% {
    opacity: 0.6;
    transform: scale(1.08);
    color: #10B981; /* Success green */
  }
  100% {
    opacity: 1;
    transform: scale(1);
    color: #111827;
  }
}

.timer-completed {
  animation: celebration-pulse 0.8s ease-in-out 4;
}
```

---

### Animation Behavior

**Trigger:**
- Animation starts when timer state transitions to `completed`
- Applied to timer display component

**Duration:**
- **Single iteration:** 0.6-0.8 seconds
- **Total duration:** 3-4 seconds (4-5 iterations)
- After animation completes, timer remains at 00:00:00 (no animation)

**User Control:**
- Animation stops immediately when user clicks "Reset"
- No manual stop button needed (auto-stops after iterations complete)

**Accessibility:**
- Animation frequency kept below 3Hz (seizure safety)
- Users with `prefers-reduced-motion` should see reduced or no animation

```css
@media (prefers-reduced-motion: reduce) {
  .timer-completed {
    animation: none;
    /* Instead: subtle color change or single pulse */
    color: #10B981;
    transition: color 0.5s ease-in-out;
  }
}
```

---

### React Implementation

**Component State:**

```typescript
const [isCompleted, setIsCompleted] = useState(false);

useEffect(() => {
  if (status === 'completed') {
    setIsCompleted(true);
    
    // Play audio
    playCheeringSound();
    
    // Reset animation flag after duration (allows re-trigger on next completion)
    setTimeout(() => {
      setIsCompleted(false);
    }, 4000); // Match animation total duration
  }
}, [status]);

return (
  <div className={`timer-display ${isCompleted ? 'timer-completed' : ''}`}>
    {formatTime(remainingSeconds)}
  </div>
);
```

---

## Additional Visual Enhancements (Optional)

### Confetti Animation

**Optional Feature:** Subtle confetti particles falling from top of card

**Implementation:**
- Use lightweight library: [canvas-confetti](https://www.npmjs.com/package/canvas-confetti)
- Trigger on timer completion
- Duration: 2-3 seconds
- Colors: Check24 blue tones + white

**Pseudo-code:**
```typescript
import confetti from 'canvas-confetti';

function triggerConfetti() {
  confetti({
    particleCount: 100,
    spread: 70,
    origin: { y: 0.6 },
    colors: ['#0066CC', '#4A90E2', '#FFFFFF'],
  });
}
```

**Decision:** **Not included in V1** (keep it minimal), consider for V2 based on user feedback

---

### Success Checkmark

**Optional:** Show large checkmark icon (✅) briefly over timer display

**Implementation:**
- Fade in checkmark after sound plays
- Display for 2 seconds
- Fade out

**Decision:** **Not included in V1** (avoid clutter), can be added later

---

### Background Color Flash

**Optional:** Briefly flash background color from blue to light green

**Decision:** **Not included in V1** (too distracting, focus on minimal design)

---

## Accessibility Considerations

### Screen Reader Announcements

**ARIA Live Region:**

```html
<div aria-live="polite" aria-atomic="true" class="sr-only">
  {status === 'completed' && 'Timer completed! Well done!'}
</div>
```

**Behavior:**
- When timer completes, screen reader announces: "Timer completed! Well done!"
- Provides non-visual feedback for blind users

---

### Motion Sensitivity

**Respect User Preferences:**

```css
@media (prefers-reduced-motion: reduce) {
  .timer-completed {
    animation: none; /* Disable blinking */
  }
}
```

**Alternative for Reduced Motion:**
- Single color change (dark gray → green)
- No blinking or pulsing
- Sound still plays (if enabled)

---

### Visual Clarity

**Ensure Effects Don't Obscure Information:**
- Timer display remains readable during blinking
- Opacity never drops below 0.4 (40%)
- Contrast ratio maintained (WCAG AA compliance)

---

## Performance Considerations

### Audio Loading Strategy

**Preload on App Mount:**
- Load sound file in background when app initializes
- Show subtle loading indicator if needed
- Cache in memory (AudioBuffer)

**File Size Optimization:**
- Compress audio file to < 200KB
- Use appropriate bitrate (128kbps MP3 sufficient)

### Animation Performance

**Use CSS Animations (GPU-Accelerated):**
- Prefer `transform` and `opacity` properties (hardware-accelerated)
- Avoid animating `width`, `height`, `top`, `left` (triggers layout reflows)

**No JavaScript-based animations:**
- CSS keyframes are more performant than `setInterval` animations

---

## Testing Requirements

### Audio Tests

**AT-001: Sound Plays on Completion**
- [ ] Start timer with 5 seconds
- [ ] Wait for completion
- [ ] Verify cheering sound plays once

**AT-002: Sound Preloading**
- [ ] Open app
- [ ] Check network tab: sound file loads in background
- [ ] Complete timer: sound plays without delay

**AT-003: Browser Autoplay Policy**
- [ ] Open app in fresh browser session (no prior interaction)
- [ ] Set timer and start
- [ ] Verify sound plays (audio context initialized on button click)

**AT-004: Audio Fallback**
- [ ] Simulate audio load failure (block network request)
- [ ] Complete timer
- [ ] Verify visual blinking still occurs (graceful degradation)

---

### Visual Tests

**VT-001: Blinking Animation**
- [ ] Complete timer
- [ ] Verify timer display blinks 4-5 times over 3-4 seconds
- [ ] Animation stops automatically

**VT-002: Animation Frequency**
- [ ] Measure blink frequency (must be < 3Hz)
- [ ] Verify no seizure risk (WCAG compliance)

**VT-003: Reduced Motion Support**
- [ ] Enable "Reduce Motion" in OS settings
- [ ] Complete timer
- [ ] Verify blinking is disabled or minimal

**VT-004: Animation Reset**
- [ ] Complete timer (animation plays)
- [ ] Click reset before animation finishes
- [ ] Verify animation stops immediately

---

### Accessibility Tests

**ACC-001: Screen Reader Announcement**
- [ ] Use screen reader (NVDA, JAWS, VoiceOver)
- [ ] Complete timer
- [ ] Verify "Timer completed!" is announced

**ACC-002: Visual Contrast**
- [ ] Verify timer display remains readable during blinking
- [ ] Check contrast ratio ≥ 4.5:1 at lowest opacity point

---

## Future Enhancements

### Sound Customization
- Multiple sound options: cheering, bell, gong, applause
- Upload custom sound files
- Volume control slider

### Visual Customization
- Choose animation style: blink, pulse, bounce, fade
- Color customization for completion state
- Confetti enable/disable toggle

### Haptic Feedback (Mobile)
- Vibrate on completion (Web Vibration API)
- Pattern: short-long-short (celebratory pattern)

### Browser Notifications
- Desktop notification when tab is inactive
- "Your timer is complete!"
- Requires user permission

### Multiple Completion Effects
- Randomize celebration effect each time (variety)
- Different effects for different timer durations (longer timer = bigger celebration)

