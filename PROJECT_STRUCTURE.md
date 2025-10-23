# FitCoach Project Structure

This document provides an overview of all files in the FitCoach gym coach voice agent project.

## 📁 Project Tree

```
fitcoach-gym-coach/
├── layercode.config.json          ⭐ UPDATED - System prompt and welcome message
├── README.md                       ⭐ NEW - Complete project documentation
├── QUICKSTART.md                   ⭐ NEW - Step-by-step setup guide
├── CHANGES.md                      ⭐ NEW - Detailed change log
│
├── app/
│   ├── page.tsx                    ✓ Original - Home page
│   ├── layout.tsx                  ⭐ UPDATED - Metadata for gym coach theme
│   ├── globals.css                 ✓ Original - Global styles
│   │
│   ├── agent/
│   │   └── page.tsx                ✓ Original - Agent page route
│   │
│   ├── api/
│   │   ├── agent/
│   │   │   └── route.ts            ⭐ UPDATED - Main agent logic with gym tools
│   │   └── authorize/
│   │       └── route.ts            ✓ Original - Session authorization
│   │
│   ├── ui/
│   │   ├── VoiceAgent.tsx          ✓ Original - Main voice agent component
│   │   ├── HeaderBar.tsx           ✓ Original - Top navigation bar
│   │   ├── ConnectionStatusIndicator.tsx ✓ Original - Connection status
│   │   ├── WebhookLogsLink.tsx     ✓ Original - Link to webhook logs
│   │   ├── MicrophoneButton.tsx    ✓ Original - Mute/unmute control
│   │   ├── MicrophoneIcon.tsx      ✓ Original - Microphone SVG icon
│   │   ├── PromptPane.tsx          ✓ Original - Display system prompt
│   │   ├── TranscriptConsole.tsx   ✓ Original - Conversation transcript
│   │   ├── SpectrumVisualizer.tsx  ✓ Original - Audio spectrum display
│   │   ├── AudioVisualization.tsx  ✓ Original - Audio amplitude bars
│   │   └── SignalPanel.tsx         ✓ Original - Audio signal panel
│   │
│   └── utils/
│       ├── msgs.ts                 ✓ Original - Message formatting utility
│       ├── updateMessages.ts       ✓ Original - Message state management
│       └── usePlayNotify.ts        ✓ Original - Audio notification hook
```

## 📄 File Descriptions

### Configuration Files

#### `layercode.config.json` ⭐ UPDATED
**Purpose**: Defines the AI agent's personality, behavior, and welcome message
**Key Content**:
- System prompt for FitCoach personal trainer persona
- Welcome message for new sessions
- Communication style guidelines
- Safety-first principles

**Modified**: Yes - Completely rewritten for gym coach use case

---

### Documentation Files

#### `README.md` ⭐ NEW
**Purpose**: Complete project documentation and overview
**Sections**:
- Project overview
- Features and capabilities
- Installation instructions
- Usage examples
- Future enhancements
- Technical stack

#### `QUICKSTART.md` ⭐ NEW
**Purpose**: Step-by-step setup and deployment guide
**Sections**:
- Prerequisites
- Installation steps
- Environment configuration
- Testing instructions
- Deployment options
- Troubleshooting tips

#### `CHANGES.md` ⭐ NEW
**Purpose**: Detailed changelog documenting all modifications
**Sections**:
- Summary of changes
- File-by-file breakdown
- Tool comparison (before/after)
- Exercise and form tips databases
- Interaction examples
- Technical implementation details

---

### Application Files

#### `app/layout.tsx` ⭐ UPDATED
**Purpose**: Root layout with metadata
**Modified**: 
- Title changed to "FitCoach - AI Personal Trainer"
- Description updated for gym coach theme

#### `app/page.tsx` ✓ Original
**Purpose**: Home page that renders VoiceAgent component
**Modified**: No changes needed

#### `app/globals.css` ✓ Original
**Purpose**: Global CSS styles with Tailwind imports
**Modified**: No changes needed

---

### API Routes

#### `app/api/agent/route.ts` ⭐ MAJOR UPDATE
**Purpose**: Main webhook handler for voice agent interactions
**Key Changes**:
1. Removed `weather` tool
2. Added `logWorkout` tool - Log exercise sessions
3. Added `suggestExercises` tool - Get exercise recommendations
4. Added `calculateCalories` tool - Estimate calories burned
5. Added `getFormTips` tool - Get proper form guidance

**Exercise Database**: 
- 6 muscle groups
- 30+ exercises total

**Form Tips Database**:
- 5 exercises with detailed tips
- Common mistakes for each

#### `app/api/authorize/route.ts` ✓ Original
**Purpose**: Handles session authorization with Layercode
**Modified**: No changes needed

---

### UI Components

#### `app/ui/VoiceAgent.tsx` ✓ Original
**Purpose**: Main voice agent interface
**Features**:
- Connection management
- Audio visualization
- Transcript display
- Microphone controls

#### `app/ui/HeaderBar.tsx` ✓ Original
**Purpose**: Top navigation with status and actions
**Features**:
- Connection status indicator
- Agent ID display
- Turn state indicator
- Webhook logs link

#### `app/ui/ConnectionStatusIndicator.tsx` ✓ Original
**Purpose**: Visual connection status display
**States**: Connected, Connecting, Error, Disconnected

#### `app/ui/MicrophoneButton.tsx` ✓ Original
**Purpose**: Microphone mute/unmute toggle button
**Features**:
- Visual state changes
- User speaking indicator
- Accessibility labels

#### `app/ui/MicrophoneIcon.tsx` ✓ Original
**Purpose**: SVG microphone icon
**Type**: Pure presentational component

#### `app/ui/PromptPane.tsx` ✓ Original
**Purpose**: Collapsible system prompt display
**Features**:
- Shows current system prompt
- Toggle open/close
- Helpful for debugging

#### `app/ui/TranscriptConsole.tsx` ✓ Original
**Purpose**: Scrollable conversation transcript
**Features**:
- Auto-scrolling
- Timestamped entries
- Role-based styling
- Delta counter support

#### `app/ui/SpectrumVisualizer.tsx` ✓ Original
**Purpose**: Animated audio spectrum bars
**Features**:
- 48 frequency bars
- Center-weighted animation
- Customizable colors
- Smooth transitions

#### `app/ui/AudioVisualization.tsx` ✓ Original
**Purpose**: Simple 5-bar audio amplitude display
**Features**:
- Peak-weighted bars
- Smooth animations
- Normalized amplitude

#### `app/ui/SignalPanel.tsx` ✓ Original
**Purpose**: Complete audio signal display panel
**Features**:
- VAD status display
- User audio spectrum
- Agent audio spectrum
- Microphone controls

#### `app/ui/WebhookLogsLink.tsx` ✓ Original
**Purpose**: Link to Layercode webhook logs dashboard
**Features**:
- Opens in new tab
- Agent-specific logs URL

---

### Utility Files

#### `app/utils/msgs.ts` ✓ Original
**Purpose**: Message formatting for console logging
**Features**:
- Concatenates text parts
- Truncates system prompts
- Pretty-prints JSON

#### `app/utils/updateMessages.ts` ✓ Original
**Purpose**: Message state management utilities
**Functions**:
- `updateMessages`: Add/update conversation entries
- `handleUserTranscriptDelta`: Process streaming transcript chunks

**Types**:
- `ConversationEntry`: Message with metadata
- `TranscriptChunk`: Individual text chunk
- `TranscriptCache`: Chunk storage map

#### `app/utils/usePlayNotify.ts` ✓ Original
**Purpose**: React hook for audio notifications
**Features**:
- Preloads audio file
- Configurable volume
- Auto-cleanup on unmount

---

## 🔑 Key Modified Files

The gym coach transformation required changes to only 3 files:

### 1. `layercode.config.json`
- **Lines changed**: Entire file (new system prompt and welcome message)
- **Impact**: Defines agent personality and behavior
- **Complexity**: Medium - requires understanding of prompt engineering

### 2. `app/api/agent/route.ts`
- **Lines changed**: ~150 lines (tool implementations)
- **Impact**: Core functionality - adds all gym coach capabilities
- **Complexity**: High - includes all tool logic and data structures

### 3. `app/layout.tsx`
- **Lines changed**: 2 lines (metadata)
- **Impact**: User-facing branding
- **Complexity**: Low - simple metadata changes

---

## 📊 File Statistics

| Category | Count | Modified | Original | New Docs |
|----------|-------|----------|----------|----------|
| Config | 1 | 1 | 0 | 0 |
| Documentation | 3 | 0 | 0 | 3 |
| React Components | 11 | 0 | 11 | 0 |
| API Routes | 2 | 1 | 1 | 0 |
| Utilities | 3 | 0 | 3 | 0 |
| Pages | 3 | 1 | 2 | 0 |
| Styles | 1 | 0 | 1 | 0 |
| **Total** | **24** | **3** | **18** | **3** |

---

## 🎯 Core Gym Coach Features

All implemented in `app/api/agent/route.ts`:

### Tools (4)
1. **logWorkout** - Track exercise sessions
2. **suggestExercises** - Get exercise recommendations
3. **calculateCalories** - Estimate energy expenditure
4. **getFormTips** - Learn proper technique

### Databases
1. **Exercise Database** - 30+ exercises across 6 muscle groups
2. **Form Tips Database** - Detailed guidance for 5+ exercises
3. **Calorie Calculation** - METs-based estimation algorithm

---

## 🚀 Getting Started

To use this project:

1. Review `README.md` for overview
2. Follow `QUICKSTART.md` for setup
3. Check `CHANGES.md` for implementation details
4. Modify `layercode.config.json` to customize behavior
5. Extend `app/api/agent/route.ts` to add features

---

## 🔧 Customization Points

### Easy Customizations (No Code)
- System prompt in `layercode.config.json`
- Welcome message in `layercode.config.json`

### Medium Customizations (Data Structures)
- Exercise database in `route.ts`
- Form tips database in `route.ts`
- Calorie calculation parameters in `route.ts`

### Advanced Customizations (New Features)
- Add new tools in `route.ts`
- Modify UI components
- Add persistent storage
- Integrate external APIs

---

## 📝 Notes

- All UI components remain unchanged - the transformation is purely backend/config
- The agent uses OpenAI's GPT-4o-mini model
- Supports up to 10 tool calls per turn (multi-step reasoning)
- In-memory conversation storage (upgrade to database for production)
- Webhook signature verification included for security
- Maximum function duration set to 300 seconds for long-running operations

---

## 💡 Tips

- Test all tools individually before complex multi-tool queries
- Monitor OpenAI API usage and costs
- Use Layercode webhook logs for debugging
- Check browser console for client-side errors
- Review terminal logs for server-side issues
- Start with simple customizations before major changes

---

## 🆘 Support

If you need help:
1. Check `QUICKSTART.md` troubleshooting section
2. Review Layercode documentation
3. Check OpenAI API status
4. Verify environment variables
5. Test webhook connectivity

---

This structure provides a complete, production-ready gym coach voice agent with room for future enhancements and customization.
