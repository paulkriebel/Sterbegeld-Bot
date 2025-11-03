# UI/UX Design Specification

## Purpose

Define the visual design, user interface components, interaction patterns, and user experience requirements for the Zeit-Timer application.

## Design Principles

1. **Clarity Over Complexity:** Every element serves a clear purpose
2. **Immediate Understanding:** Users should intuitively know what to do
3. **Minimal Friction:** Reduce steps between landing and starting a timer
4. **Delightful Feedback:** Celebrate accomplishments with positive reinforcement
5. **Accessibility First:** Usable by everyone, regardless of ability

## Color Palette

### Primary Colors (Check24 Blue Inspiration)
- **Primary Blue:** `#003063` (Dark blue - main background)
- **Accent Blue:** `#0066CC` (Bright blue - interactive elements)
- **Light Blue:** `#4A90E2` (Hover states, secondary elements)

### Neutral Colors
- **White:** `#FFFFFF` (Text, timer display, input backgrounds)
- **Gray 100:** `#F7F9FC` (Light backgrounds)
- **Gray 300:** `#D1D5DB` (Borders, disabled states)
- **Gray 600:** `#4B5563` (Secondary text)
- **Gray 900:** `#111827` (Dark text on light backgrounds)

### State Colors
- **Success Green:** `#10B981` (Timer completed - not primary, subtle use)
- **Warning Orange:** `#F59E0B` (Low time warning - optional feature)
- **Error Red:** `#EF4444` (Validation errors)

### Background
- **Page Background:** `#003063` (Check24 blue - primary blue)
- **Card Background:** `#FFFFFF` with slight shadow/elevation

## Typography

### Font Family
- **Primary Font:** Inter, system-ui, -apple-system, sans-serif
- **Monospace (Timer Display):** 'Roboto Mono', 'SF Mono', Consolas, monospace

### Font Sizes (Tailwind Scale)
- **Timer Display:** `text-8xl` (96px) on desktop, `text-6xl` (60px) on mobile
- **Heading:** `text-2xl` (24px)
- **Body:** `text-base` (16px)
- **Small Text:** `text-sm` (14px)
- **Button Labels:** `text-lg` (18px)

### Font Weights
- **Regular:** 400 (body text)
- **Medium:** 500 (labels, secondary headings)
- **Semibold:** 600 (buttons, primary headings)
- **Bold:** 700 (timer display)

## Layout Structure

### Desktop Layout (> 1024px)
```
┌─────────────────────────────────────────────────────┐
│                                                     │
│                 [Page Background: #003063]          │
│                                                     │
│         ┌────────────────────────────────┐          │
│         │                                │          │
│         │   [White Card - Elevated]      │          │
│         │                                │          │
│         │      ┌──────────────┐          │          │
│         │      │  00:00:00    │  ← Large timer      │
│         │      └──────────────┘          │          │
│         │                                │          │
│         │   ┌───┐  ┌───┐  ┌───┐          │          │
│         │   │ H │  │ M │  │ S │  ← Input fields     │
│         │   └───┘  └───┘  └───┘          │          │
│         │                                │          │
│         │  [5 Min] [10 Min] [25 Min]     │  ← Presets│
│         │                                │          │
│         │     [Start Timer Button]       │          │
│         │                                │          │
│         └────────────────────────────────┘          │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Mobile Layout (< 640px)
- Vertically stacked
- Full-width card with padding
- Slightly smaller timer display
- Touch-friendly button sizes (min 44x44px)

## Component Specifications

### 1. Timer Display Component

**Visual Design:**
- **Font:** Roboto Mono, bold (700)
- **Size:** 96px (desktop), 60px (mobile)
- **Color:** `#111827` (dark gray on white card)
- **Format:** `HH:MM:SS` (always show hours, even if 00)
- **Alignment:** Center
- **Letter Spacing:** Slightly increased for readability (`tracking-wide`)

**States:**
- **Idle:** Normal color, no animation
- **Running:** No visual change (clean, minimal distraction)
- **Paused:** Subtle opacity reduction (0.7) to indicate inactive state
- **Completed:** Blinking animation (see Audio/Visual Effects spec)

**Behavior:**
- Updates every second
- Smooth transition (no jarring jumps)
- Accessible: ARIA live region announces time remaining

---

### 2. Timer Input Component

**Visual Design:**
- Three input fields side-by-side: **Hours**, **Minutes**, **Seconds**
- Each field:
  - **Width:** 100px (desktop), 80px (mobile)
  - **Height:** 60px
  - **Border:** 2px solid `#D1D5DB`, rounded corners (8px)
  - **Background:** `#FFFFFF`
  - **Text:** Center-aligned, `text-2xl` (24px), monospace font
  - **Label:** Small text above field ("Hours", "Minutes", "Seconds")

**Spinner Controls:**
- Up/Down arrows on right side of each field
- **Icon:** Simple chevron up/down (Lucide icons or similar)
- **Size:** 20x20px
- **Color:** `#4B5563` (gray), hover: `#0066CC` (accent blue)
- **Interaction:** Click to increment/decrement by 1

**Input Behavior:**
- **Manual Entry:** Users can type directly
- **Validation:** 
  - Hours: 0-99
  - Minutes: 0-59
  - Seconds: 0-59
  - Auto-correct out-of-range values on blur
- **Spinner Interaction:**
  - Click up arrow: increment by 1
  - Click down arrow: decrement by 1
  - Hold: continuous increment/decrement (acceleration after 1s)
  - Wrap: 59 → 60 becomes 0 (or next unit increments)
- **Focus State:** Blue outline (`#0066CC`, 2px)
- **Keyboard Navigation:** Tab between fields, arrow keys to adjust

**Accessibility:**
- Labels associated with inputs (`htmlFor`)
- ARIA labels for spinner buttons ("Increase hours", "Decrease hours", etc.)
- Keyboard-only operation fully supported

---

### 3. Timer Presets Component

**Visual Design:**
- Three buttons horizontally aligned
- **Buttons:**
  - **Width:** Auto (padding-based)
  - **Height:** 48px
  - **Padding:** 16px horizontal
  - **Border:** 2px solid `#0066CC` (accent blue)
  - **Background:** Transparent (white card background)
  - **Text:** `#0066CC`, semibold (600), `text-base` (16px)
  - **Border Radius:** 8px
  - **Spacing:** 12px gap between buttons

**Button Labels:**
- "5 Min"
- "10 Min"
- "25 Min"

**Interaction:**
- **Hover:** Background becomes `#E6F0FF` (very light blue)
- **Active/Click:** Scale down slightly (0.95), quick feedback
- **Focus:** Outline visible (`#0066CC`, 2px offset)
- **Action:** Instantly sets timer to preset value and auto-fills input fields

**Accessibility:**
- Clear labels ("Set timer to 5 minutes")
- Keyboard accessible (Tab + Enter)

---

### 4. Timer Controls Component

**Primary Button: "Start Timer" / "Pause" / "Resume"**

**Visual Design:**
- **Width:** 240px (desktop), full-width on mobile
- **Height:** 56px
- **Background:** `#0066CC` (accent blue)
- **Text:** White (`#FFFFFF`), semibold (600), `text-lg` (18px)
- **Border Radius:** 12px
- **Shadow:** Subtle elevation (`shadow-lg`)

**States:**
- **Idle:** "Start Timer"
- **Running:** "Pause" (button color same, text changes)
- **Paused:** "Resume" (or "Start Timer" again)
- **Disabled:** Opacity 0.5, cursor not-allowed (when no time set)

**Interaction:**
- **Hover:** Background darkens to `#0052A3`
- **Active:** Scale down (0.97)
- **Focus:** Visible outline

**Secondary Button: "Reset" (appears when timer has started)**

**Visual Design:**
- **Width:** Auto
- **Height:** 40px
- **Background:** Transparent
- **Text:** `#4B5563` (gray), medium (500), `text-sm`
- **Border:** None
- **Position:** Below primary button, center-aligned

**Interaction:**
- **Hover:** Text color changes to `#111827` (darker)
- **Action:** Resets timer to initial value, status to 'idle'

**Accessibility:**
- ARIA labels clearly indicate action
- Keyboard shortcuts:
  - **Space:** Start/Pause
  - **Escape:** Reset

---

### 5. Card Container

**Visual Design:**
- **Background:** `#FFFFFF`
- **Max Width:** 500px
- **Padding:** 48px (desktop), 24px (mobile)
- **Border Radius:** 16px
- **Shadow:** `0 10px 40px rgba(0, 0, 0, 0.15)` (elevated)
- **Margin:** Centered vertically and horizontally on page

**Layout:**
- Flexbox column, center-aligned
- Consistent spacing between sections (24px gap)

---

## Interaction Patterns

### User Flow: Setting a Timer

1. **Landing:**
   - User sees white card on blue background
   - Timer display shows "00:00:00"
   - Input fields show "0", "0", "0"
   - "Start Timer" button is disabled (grayed out)

2. **Option A: Manual Input**
   - User clicks on Hours field → types "1"
   - User tabs to Minutes field → types "30"
   - User tabs to Seconds field → types "0"
   - "Start Timer" button becomes enabled (blue, clickable)

3. **Option B: Spinner Controls**
   - User clicks up arrow on Minutes field multiple times
   - Timer input updates live
   - "Start Timer" button becomes enabled

4. **Option C: Preset Button**
   - User clicks "5 Min" preset
   - Input fields auto-populate: Hours=0, Minutes=5, Seconds=0
   - "Start Timer" button becomes enabled
   - (Optional: Timer could auto-start after preset selection)

5. **Starting:**
   - User clicks "Start Timer" or presses Space
   - Timer display begins counting down: 05:00, 04:59, 04:58...
   - Button label changes to "Pause"
   - Input fields become disabled (grayed out, not editable)
   - "Reset" link appears below button

6. **Pausing:**
   - User clicks "Pause"
   - Timer freezes at current value
   - Button label changes to "Resume"
   - Timer display opacity reduces slightly

7. **Resuming:**
   - User clicks "Resume"
   - Timer continues from paused value

8. **Completion:**
   - Timer reaches 00:00:00
   - Cheering fans sound plays
   - Timer display blinks (see Audio/Visual Effects spec)
   - Button disappears or shows "Start New Timer"
   - Confetti animation (optional, subtle)

9. **Resetting:**
   - User clicks "Reset" link or presses Escape
   - Timer returns to initial value
   - Status returns to idle
   - Input fields become editable again
   - Button label returns to "Start Timer"

---

## Responsive Behavior

### Mobile (< 640px)
- Card takes 90% width, centered
- Timer display: `text-6xl` (60px)
- Input fields: Full width, stacked vertically with labels above
- Preset buttons: Stacked vertically or smaller horizontal layout
- Primary button: Full width
- Padding: 24px inside card

### Tablet (640px - 1024px)
- Card: 600px max width
- Similar layout to desktop, slightly smaller sizing

### Desktop (> 1024px)
- Card: 500px max width, centered
- Full sizing as specified above

---

## Accessibility Requirements

### Keyboard Navigation
- **Tab:** Move between focusable elements (inputs, buttons, spinners)
- **Shift+Tab:** Move backwards
- **Space:** Activate focused button (Start/Pause)
- **Enter:** Activate focused button
- **Escape:** Reset timer
- **Arrow Up/Down:** Increment/decrement focused input field

### Screen Reader Support
- ARIA labels on all interactive elements
- ARIA live region for timer display (announces time remaining periodically)
- Descriptive button labels (not just "Start", but "Start countdown timer")
- Form labels properly associated with inputs

### Visual Accessibility
- **Contrast Ratio:** All text meets WCAG AA (4.5:1 minimum)
- **Focus Indicators:** Clearly visible, 2px outline in accent blue
- **Motion:** Blinking effect should not be too aggressive (max 3Hz to avoid seizure risk)
- **Text Size:** All text scalable (no pixel-based font sizes in production)

### Alternative Input Methods
- Fully operable with keyboard only
- Touch targets: minimum 44x44px on mobile
- No hover-only interactions (all functionality accessible via click/tap)

---

## Animation & Transitions

### Micro-interactions
- **Button Hover:** 200ms ease-in-out transition
- **Button Click:** 100ms scale transform
- **Timer Update:** No animation (instant update each second)
- **Input Focus:** 150ms border color transition
- **Preset Button Click:** Slight scale animation (0.95) for 100ms

### State Transitions
- **Idle → Running:** Smooth button label change (crossfade)
- **Running → Paused:** Timer display opacity fade (300ms)
- **Paused → Running:** Opacity fade back (300ms)

### Completion Animation
- See `05-audio-visual-effects.md` for detailed blink/celebration spec

---

## Error States & Validation

### Input Validation Errors
- **Scenario:** User enters invalid value (e.g., minutes > 59)
- **Visual Feedback:**
  - Red border on invalid field (`#EF4444`)
  - Small error message below field: "Must be 0-59"
  - Error disappears on correction

### No Time Set Error
- **Scenario:** User clicks "Start Timer" with 00:00:00
- **Visual Feedback:**
  - Button disabled state (prevents click)
  - Optional: Toast message "Please set a time first"

### Audio Playback Failure
- **Scenario:** Browser blocks audio playback
- **Fallback:** Visual-only celebration (blink effect only)
- **Optional:** Small icon/message: "Enable sound for audio celebration"

---

## Loading States

### Initial Load
- Show card immediately (no skeleton screen needed for simple app)
- Preload audio file in background (show small loading indicator if needed)

### Audio Loading
- If audio file is large, show small loading indicator near timer
- Fallback if audio fails to load: visual-only feedback

---

## Empty States

### First Visit
- Timer shows "00:00:00"
- Clear call-to-action: "Set a time to begin" (subtle text above inputs)

---

## Future UX Enhancements

- **Dark Mode:** Toggle for dark theme
- **Custom Preset Editor:** Allow users to create their own presets
- **Timer Templates:** Save frequently used timer configurations
- **Progress Ring:** Circular progress indicator around timer display
- **Fullscreen Mode:** Hide inputs/controls during countdown (focus mode)
- **Color Themes:** Allow users to choose from preset color schemes
