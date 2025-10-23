# FitCoach - AI Personal Trainer Voice Agent

This is a Layercode voice agent configured as an AI personal fitness trainer. FitCoach provides workout guidance, exercise suggestions, form tips, and motivation through natural voice conversations.

## What Changed

This application has been updated from a generic voice agent to a specialized gym coach with the following modifications:

### 1. Configuration (`layercode.config.json`)

Updated the system prompt and welcome message to create an enthusiastic, knowledgeable personal trainer persona that:
- Provides personalized workout recommendations
- Offers clear exercise instructions with emphasis on form and safety
- Motivates and encourages users throughout their fitness journey
- Answers questions about nutrition, recovery, and training principles
- Suggests workout routines for different goals (strength, endurance, weight loss, muscle building)

### 2. Gym Coach Tools (`app/api/agent/route.ts`)

Replaced the generic weather tool with four specialized fitness tools:

#### **logWorkout**
Logs workout sessions with detailed information:
- Exercise name
- Sets and reps completed
- Weight used (optional)
- Additional notes

Example: "Log 3 sets of 10 reps of bench press at 185 pounds"

#### **suggestExercises**
Suggests exercises based on:
- Target muscle group (chest, back, legs, shoulders, arms, core)
- Available equipment (dumbbells, barbell, bodyweight, resistance bands, machines)
- Fitness goal (strength, hypertrophy, endurance, weight loss)
- Difficulty level (beginner, intermediate, advanced)

Example: "What are good chest exercises with dumbbells?"

#### **calculateCalories**
Estimates calories burned during workouts:
- Exercise type (running, cycling, weightlifting, HIIT)
- Duration in minutes
- Intensity level (low, moderate, high)
- Body weight (optional for more accurate calculation)

Example: "How many calories did I burn running for 30 minutes at high intensity?"

#### **getFormTips**
Provides proper form guidance and common mistakes for exercises:
- Key form tips for correct execution
- Common mistakes to avoid
- Safety considerations

Includes detailed tips for:
- Squats
- Bench Press
- Deadlifts
- Push-ups
- Planks

Example: "What's the proper form for squats?"

### 3. Updated Metadata (`app/layout.tsx`)

Changed the page title and description to reflect the gym coach theme:
- Title: "FitCoach - AI Personal Trainer"
- Description: "Your AI-powered personal fitness trainer for workouts, nutrition, and motivation"

## How It Works

1. **Session Start**: FitCoach greets the user and asks what they're working on today
2. **Voice Interaction**: Users can ask questions, request exercise suggestions, log workouts, or get form tips
3. **Tool Activation**: FitCoach automatically calls the appropriate tools based on the conversation:
   - When users mention completing a workout → `logWorkout`
   - When users ask for exercise ideas → `suggestExercises`
   - When users want to know calories burned → `calculateCalories`
   - When users need form help → `getFormTips`
4. **Real-time Response**: The agent provides immediate feedback and guidance

## Example Conversations

**Workout Logging:**
- User: "I just did 4 sets of 12 push-ups"
- FitCoach: *logs the workout* "Great work! Logged 4 sets of 12 reps for push-ups."

**Exercise Suggestions:**
- User: "What exercises should I do for back with dumbbells?"
- FitCoach: *suggests exercises* "For back with dumbbells, try Dumbbell Rows, Bent-Over Rows, and Single-Arm Rows."

**Calorie Calculation:**
- User: "I ran for 45 minutes at high intensity, how many calories did I burn?"
- FitCoach: *calculates calories* "Great job! You burned approximately 600 calories during that 45-minute high-intensity run."

**Form Tips:**
- User: "Can you give me tips on proper deadlift form?"
- FitCoach: *provides form tips* "For deadlifts, keep the bar close to your body, maintain a neutral spine throughout, push through your heels, and drive your hips forward at the top. Common mistakes to avoid are rounding your back, starting with hips too low, and jerking the bar."

## Installation & Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Configure environment variables:
   ```
   LAYERCODE_API_KEY=your_api_key
   LAYERCODE_WEBHOOK_SECRET=your_webhook_secret
   OPENAI_API_KEY=your_openai_key
   NEXT_PUBLIC_LAYERCODE_AGENT_ID=your_agent_id
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Future Enhancements

Potential improvements for the gym coach agent:

1. **Persistent Workout History**: Connect to a database to store and retrieve workout history
2. **Progress Tracking**: Track progress over time with charts and statistics
3. **Custom Workout Plans**: Generate multi-week workout programs based on goals
4. **Nutrition Advice**: Add a nutrition tracking tool
5. **Rest Timer**: Implement rest period timing between sets
6. **Video Demonstrations**: Link to exercise demonstration videos
7. **Achievement System**: Celebrate milestones and personal records
8. **Integration with Fitness Apps**: Connect with popular fitness tracking apps

## Technical Stack

- **Next.js 14+**: React framework with App Router
- **Layercode SDK**: Voice agent infrastructure
- **OpenAI GPT-4o-mini**: LLM for conversation handling
- **AI SDK**: Vercel's AI SDK for streaming and tool calling
- **TypeScript**: Type-safe development
- **Tailwind CSS**: Styling

## Files Modified

1. `layercode.config.json` - System prompt and welcome message
2. `app/api/agent/route.ts` - Replaced weather tool with gym coach tools
3. `app/layout.tsx` - Updated metadata for gym coach theme

All other files remain unchanged from the original Layercode voice agent template.
