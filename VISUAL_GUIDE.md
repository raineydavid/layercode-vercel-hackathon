# FitCoach Visual Guide

This guide helps you visualize the FitCoach gym coach interface before running the application.

## 🎨 Color Theme Preview

```
Primary Colors:
█████ #FF4500 - Energetic Orange-Red (Main brand)
█████ #FF6B35 - Light Orange (Hover states)
█████ #00D4FF - Electric Blue (Coach/Assistant)
█████ #00FF88 - Bright Green (Active/Connected)
█████ #FFD700 - Gold (Achievements/Data)

Background:
█████ #0A0A0A - Almost Black (Main background)
█████ #1A1A1A - Dark Gray (Cards/Surfaces)
```

## 📱 Landing Page (Not Connected)

```
╔═══════════════════════════════════════════════════════════╗
║  🏋️ FitCoach      ● Connected    ID: abc12345  [Docs]    ║
╚═══════════════════════════════════════════════════════════╝

┌───────────────────────────────────────────────────────────┐
│                                                           │
│              [Animated Background Gradients]              │
│                                                           │
│                    ┌─────────────┐                        │
│                    │   🏋️‍♀️ Icon   │  ← Pulsing orange    │
│                    │   in Orange  │     gradient circle  │
│                    │   Circle     │                       │
│                    └─────────────┘                        │
│                                                           │
│              ╔═══════════════════╗                        │
│              ║    FitCoach       ║  ← Gradient text      │
│              ╚═══════════════════╝     (orange→gold)     │
│                                                           │
│              AI Personal Trainer  ← Electric blue         │
│                                                           │
│      Ready to crush your fitness goals?                  │
│  Connect to start your personalized training session     │
│              with voice-powered coaching                 │
│                                                           │
│            ┌────────────────────────┐                    │
│            │  ▶ Start Workout       │  ← Orange gradient │
│            │     Session            │     button with    │
│            └────────────────────────┘     glow effect    │
│                                                           │
│     ● Real-time Voice   ● AI Powered   ● 24/7 Available │
│     Green               Gold           Blue              │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

## 🎙️ Connected State - Main Interface

```
╔═══════════════════════════════════════════════════════════╗
║  🏋️ FitCoach  ● Connected  ID: abc12  Turn: 🤖 Coach  🏁 End║
╚═══════════════════════════════════════════════════════════╝

┌─────────────────┐    ┌──────────┐    ┌─────────────────┐
│ 💪 Your Audio   │    │          │    │ 🤖 Coach Audio  │
│                 │    │   ┌──┐   │    │                 │
│ ████████████████│    │   │🎤│   │    │ ████████████████│
│ ||||||||||||||||│    │   └──┘   │    │ ||||||||||||||||│
│ Spectrum bars   │    │  Orange   │    │ Spectrum bars   │
│ Purple accent   │    │  glowing  │    │ Cyan accent     │
│                 │    │  circle   │    │                 │
│                 │    │          │    │                 │
│                 │    │ 🎤 Live   │    │                 │
└─────────────────┘    └──────────┘    └─────────────────┘

┌───────────────────────────────────────────────────────────┐
│ 📊 Workout Session Log                         3 events  │ ← Orange→Blue
├───────────────────────────────────────────────────────────┤  gradient
│ 14:23:45  💪 You      Hello, I want to log a workout    │
│ 14:23:48  🤖 Coach    Great! Tell me about your workout  │
│ 14:23:52  📊 Data     MIC → unmuted                      │
└───────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────┐
│ ▲ System Prompt                                    Show  │
└───────────────────────────────────────────────────────────┘
```

## 🎤 Microphone Button States

### Idle (Not Speaking)
```
     ┌──────────────────┐
     │   ┏━━━━━━━━━┓    │
     │   ┃         ┃    │  ← Orange border (4px)
     │   ┃   🎤    ┃    │    Dark gradient background
     │   ┃         ┃    │    Orange glow
     │   ┗━━━━━━━━━┛    │
     └──────────────────┘
          128x128px
```

### Speaking (Active)
```
     ┌──────────────────┐
  ╔══╧══════════════════╧══╗
  ║  ┏━━━━━━━━━┓          ║  ← Green border (4px)
  ║  ┃         ┃  ~~~     ║    Green gradient background
  ║  ┃   🎤    ┃  Pulse   ║    Animated pulsing glow
  ║  ┃         ┃  ~~~     ║    "Speaking..." indicator
  ║  ┗━━━━━━━━━┛          ║
  ╚══╤══════════════════╤══╝
     └──────────────────┘
```

### Muted
```
     ┌──────────────────┐
     │   ┏━━━━━━━━━┓    │
     │   ┃    ╱    ┃    │  ← Red border (4px)
     │   ┃   🎤╱   ┃    │    Red gradient background
     │   ┃  ╱      ┃    │    Diagonal line through
     │   ┗━━━━━━━━━┛    │    Red glow
     └──────────────────┘
```

## 📊 Status Indicators

### Connection Status
```
Connected:
┌────────────────────┐
│ ● ● Connected      │  ← Green, pulsing
└────────────────────┘

Connecting:
┌────────────────────┐
│ ◐ ◐ Connecting     │  ← Gold, pulsing
└────────────────────┘

Disconnected:
┌────────────────────┐
│ ○ ○ Disconnected   │  ← Red
└────────────────────┘
```

### Turn Indicator
```
Your Turn:
┌─────────────┐
│ Turn: 💪 You │  ← Purple border & glow
└─────────────┘

Coach Turn:
┌──────────────────┐
│ Turn: 🤖 Coach   │  ← Cyan border & glow
└──────────────────┘

Thinking:
┌──────────────────┐
│ Turn: ⟳ Thinking │  ← Spinner animation
└──────────────────┘
```

## 🎨 UI Element Breakdown

### Header Bar
```
┌─────────────────────────────────────────────────────────┐
│ 🏋️FitCoach  ● Connected  ID:abc  [Turn:💪You]  [🏁End] │
│   Orange     Green dot    Gray   Purple box   Orange   │
│   gradient                hover   w/ glow     gradient │
└─────────────────────────────────────────────────────────┘
```

### Role Badges in Transcript
```
💪 You    - Purple border, purple/10 background
🤖 Coach  - Cyan border, cyan/10 background
📊 Data   - Gray border, gray/50 background
```

### Buttons
```
Primary Action (Start/End):
┌──────────────────────────┐
│ ▶ Text                   │  ← Orange→Light Orange gradient
│   with icon              │    Hover: glow + scale up
└──────────────────────────┘    Active: scale down

Secondary Action:
┌──────────────────────────┐
│ 📖 Text                  │  ← Gray border, dark background
│   with icon              │    Hover: colored border
└──────────────────────────┘
```

### Audio Spectrum Visualizers
```
┌─────────────────────────────┐
│ Label                       │
├─────────────────────────────┤
│ ▂▃▅▇█▇▅▃▂▁▂▃▅▇█▇▅▃▂▁▂▃▅▇█ │  ← Animated bars
│ Center bars are tallest     │    Colored gradient
│ Edges are shortest          │    Smooth motion
└─────────────────────────────┘
```

## 🎭 Visual Effects

### Animations

1. **Top Accent Bar**
   ```
   ████████████████████████████
   ← Orange ↔ Blue (3s loop) →
   ████████████████████████████
   ```

2. **Pulsing Glow**
   ```
   Regular:  ●
   Pulse 1:  ◉  ← Grows
   Pulse 2:  ⦿  ← Shrinks
   Repeat
   ```

3. **Gradient Shift**
   ```
   Frame 1: [Orange-----Blue]
   Frame 2: [---Orange-----Blu]
   Frame 3: [Blue-----Orange]
   ```

### Hover Effects

```
Button at Rest:          Button on Hover:
┌──────────┐            ┌────────────┐
│  Click   │    →       │   Click    │  ← Scale 1.05
└──────────┘            └────────────┘     + Glow

Button on Click:
┌────────┐              ← Scale 0.95
│ Click  │                Immediate feedback
└────────┘
```

## 📐 Layout Composition

### Desktop (Wide Screen)
```
╔═════════════════════════════════════════════════════════╗
║                    Header Bar                           ║
╠═════════════════════════════════════════════════════════╣
║          ║                    ║                         ║
║  User    ║    Microphone      ║    Coach               ║
║  Audio   ║    Control         ║    Audio               ║
║  Viz     ║    (Center)        ║    Viz                 ║
║          ║                    ║                         ║
╠═════════════════════════════════════════════════════════╣
║                                                         ║
║              Workout Session Log                        ║
║              (Scrollable Transcript)                    ║
║                                                         ║
╠═════════════════════════════════════════════════════════╣
║              System Prompt (Collapsible)                ║
╚═════════════════════════════════════════════════════════╝
```

### Mobile (Narrow Screen)
```
╔═══════════════════════╗
║     Header Bar        ║
╠═══════════════════════╣
║                       ║
║    Microphone         ║
║    Control            ║
║    (Center)           ║
║                       ║
╠═══════════════════════╣
║                       ║
║  Workout Session Log  ║
║  (Most of screen)     ║
║                       ║
╠═══════════════════════╣
║  System Prompt        ║
╚═══════════════════════╝
```

## 🎯 Key Visual Patterns

### Borders
- **2px**: Standard cards and elements
- **3px**: Top accent bar
- **4px**: Microphone button (emphasis)

### Rounded Corners
- **8px** (`rounded-lg`): Small elements
- **12px** (`rounded-xl`): Cards, major elements
- **Full** (`rounded-full`): Buttons, indicators

### Shadows
- **Standard**: `shadow-lg` - Subtle depth
- **Glow**: Colored box-shadow matching element color
- **Strong**: `shadow-2xl` - Deep elevation

### Backdrop Effects
- **Blur**: `backdrop-blur-sm` - Frosted glass effect
- **Opacity**: 80-90% - Semi-transparent layers
- **Gradients**: Subtle diagonal gradients

## 💡 Visual Hierarchy

```
Level 1 (Most Prominent):
├─ Microphone Button (128px, gradient, glow)
├─ Start Workout Button (gradient, large)
└─ FitCoach Logo (gradient text, icon)

Level 2 (Important):
├─ Turn Indicator (colored, glowing box)
├─ Connection Status (animated dot)
└─ Session Log Header (gradient bar)

Level 3 (Supporting):
├─ Audio Visualizers (animated bars)
├─ Role Badges (colored borders)
└─ Action Buttons (bordered cards)

Level 4 (Context):
├─ Timestamps (small, monospace)
├─ Agent ID (truncated display)
└─ System Prompt (collapsible)
```

## 🎨 Brand Identity Elements

### Logo Components
```
┌─────────────┐
│   ╔═══╗     │  Dumbbell icon
│   ║🏋️‍♀️ ║     │  Orange gradient circle
│   ╚═══╝     │  White stroke
└─────────────┘

  FitCoach        Gradient text (Orange→Gold)
  AI Personal     Electric blue tagline
  Trainer
```

### Color Associations
```
💪 YOU      → Purple (#C4B5FD)  - User actions
🤖 COACH    → Cyan (#00D4FF)    - AI responses
📊 DATA     → Gold (#FFD700)    - System events
🎯 ACTIONS  → Orange (#FF4500)  - Primary buttons
✅ SUCCESS  → Green (#00FF88)   - Connected/Active
⚠️ WARNING  → Gold (#FFD700)    - Connecting
❌ ERROR    → Red (#DC2626)     - Muted/Error
```

## 📱 Responsive Breakpoints

```
Mobile (<768px):
- Single column layout
- Hide audio visualizers
- Larger touch targets
- Simplified header

Tablet (768-1024px):
- Adjusted grid
- Maintain key features
- Optimize spacing

Desktop (>1024px):
- Full 3-column layout
- All features visible
- Maximum information density
```

---

This visual guide provides a text-based preview of the FitCoach interface. The actual UI includes smooth animations, gradient effects, and interactive elements that bring these static representations to life.

For complete implementation details, see [UI_UPDATES.md](./UI_UPDATES.md).
