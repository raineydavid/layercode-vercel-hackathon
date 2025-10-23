# Quick Start Guide - FitCoach Gym Coach Voice Agent

This guide will help you get your FitCoach AI personal trainer up and running in minutes.

## Prerequisites

- Node.js 18+ installed
- npm or yarn package manager
- Layercode account and API credentials
- OpenAI API key

## Step 1: Install Dependencies

```bash
npm install
```

Required dependencies (should be in package.json):
- `next` - Next.js framework
- `@layercode/react-sdk` - Layercode React SDK
- `@layercode/node-server-sdk` - Layercode Node SDK
- `@ai-sdk/openai` - AI SDK for OpenAI
- `ai` - Vercel AI SDK
- `zod` - Schema validation
- `react` and `react-dom`
- `tailwindcss` - Styling

## Step 2: Configure Environment Variables

Create a `.env.local` file in the root directory:

```bash
# Layercode Configuration
LAYERCODE_API_KEY=your_layercode_api_key_here
LAYERCODE_WEBHOOK_SECRET=your_webhook_secret_here
NEXT_PUBLIC_LAYERCODE_AGENT_ID=your_agent_id_here

# Optional: Custom Layercode API URL (only if using a custom endpoint)
# LAYERCODE_API_URL=https://api.layercode.com

# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key_here
```

### Where to Find These Values:

1. **LAYERCODE_API_KEY**: 
   - Go to https://dash.layercode.com
   - Navigate to Settings → API Keys
   - Create or copy your API key

2. **LAYERCODE_WEBHOOK_SECRET**: 
   - Go to your agent settings in Layercode dashboard
   - Navigate to Webhooks section
   - Copy or generate webhook secret

3. **NEXT_PUBLIC_LAYERCODE_AGENT_ID**: 
   - Create or select an agent in Layercode dashboard
   - Copy the agent ID from the URL or agent settings

4. **OPENAI_API_KEY**: 
   - Go to https://platform.openai.com
   - Navigate to API Keys
   - Create a new secret key

## Step 3: Configure Layercode Agent Settings

In your Layercode dashboard (https://dash.layercode.com):

1. **Create a new agent** or select existing one
2. **Set webhook URL** to: `https://your-domain.com/api/agent`
   - For local development: Use ngrok or similar to expose localhost
   - For production: Use your deployed URL

3. **Configure voice settings**:
   - Choose TTS voice (recommended: natural-sounding voice)
   - Set voice speed and pitch to preference
   - Enable VAD (Voice Activity Detection)

4. **Set system prompt** (optional - already in config file):
   - The system prompt is loaded from `layercode.config.json`
   - You can override it in Layercode dashboard if needed

## Step 4: Run Development Server

```bash
npm run dev
```

The app will be available at http://localhost:3000

## Step 5: Test the Agent

1. **Open browser** to http://localhost:3000
2. **Click "Connect"** button
3. **Allow microphone access** when prompted
4. **Start talking** - FitCoach will greet you!

### Test Commands:

Try these example phrases:

**Workout Logging:**
- "I just did 3 sets of 10 bench press at 185 pounds"
- "Log 4 sets of 12 push-ups"
- "I completed 5 sets of squats at 225"

**Exercise Suggestions:**
- "What are good chest exercises with dumbbells?"
- "Suggest some leg exercises for beginners"
- "I need back exercises with no equipment"

**Calorie Calculation:**
- "How many calories did I burn running for 30 minutes at high intensity?"
- "Calculate calories for 45 minutes of moderate cycling"

**Form Tips:**
- "What's proper form for deadlifts?"
- "Give me squat form tips"
- "How do I do push-ups correctly?"

## Step 6: Deploy to Production

### Option A: Deploy to Vercel

1. **Push to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit - FitCoach gym coach"
   git push
   ```

2. **Connect to Vercel**:
   - Go to https://vercel.com
   - Import your repository
   - Add environment variables
   - Deploy!

3. **Update Layercode webhook URL**:
   - Set to: `https://your-vercel-url.vercel.app/api/agent`

### Option B: Deploy to Other Platforms

The app can be deployed to any platform that supports Next.js:
- **Netlify**: Configure build command and environment variables
- **AWS Amplify**: Connect GitHub repo and configure
- **Railway**: Deploy from GitHub with env vars
- **Self-hosted**: Use `npm run build` and `npm start`

## Customization Guide

### Modify System Prompt

Edit `layercode.config.json`:

```json
{
  "prompt": "Your custom system prompt here...",
  "welcome_message": "Your custom welcome message..."
}
```

### Add More Tools

Edit `app/api/agent/route.ts` and add new tools:

```typescript
const yourNewTool = tool({
  description: 'Description of what this tool does',
  inputSchema: z.object({
    param1: z.string().describe('Parameter description'),
    param2: z.number().describe('Another parameter')
  }),
  execute: async ({ param1, param2 }) => {
    stream.data({ isThinking: true });
    // Your tool logic here
    stream.data({ isThinking: false });
    return { result: 'Your result' };
  }
});

// Add to tools object
const { textStream } = streamText({
  // ...
  tools: { logWorkout, suggestExercises, calculateCalories, getFormTips, yourNewTool },
  // ...
});
```

### Extend Exercise Database

In `app/api/agent/route.ts`, expand the exercise database:

```typescript
const exerciseDatabase: Record<string, string[]> = {
  chest: ['Push-ups', 'Bench Press', /* add more */],
  back: ['Pull-ups', 'Rows', /* add more */],
  // Add more muscle groups
  fullbody: ['Burpees', 'Thrusters', 'Turkish Get-ups'],
  // ...
};
```

### Add More Form Tips

In `app/api/agent/route.ts`, expand form tips database:

```typescript
const formTipsDatabase: Record<string, { tips: string[]; mistakes: string[] }> = {
  squat: { /* ... */ },
  // Add more exercises
  'leg press': {
    tips: ['Foot placement at shoulder width', /* ... */],
    mistakes: ['Locking knees', /* ... */]
  },
  // ...
};
```

## Troubleshooting

### Issue: "Cannot connect to agent"

**Solutions:**
- Check `NEXT_PUBLIC_LAYERCODE_AGENT_ID` is correct
- Verify Layercode API key is valid
- Ensure webhook URL is properly configured
- Check browser console for errors

### Issue: "Microphone not working"

**Solutions:**
- Allow microphone permissions in browser
- Check browser microphone settings
- Try different browser (Chrome/Edge recommended)
- Test microphone in system settings

### Issue: "Tools not being called"

**Solutions:**
- Verify OpenAI API key is valid and has credits
- Check system prompt is loaded correctly
- Review console logs for tool execution
- Test with explicit commands like "log my workout"

### Issue: "Audio not playing"

**Solutions:**
- Check browser audio permissions
- Verify audio output device
- Check Layercode TTS configuration
- Review browser console for audio errors

### Issue: "Webhook signature invalid"

**Solutions:**
- Verify `LAYERCODE_WEBHOOK_SECRET` matches dashboard
- Ensure webhook URL is correct
- Check server logs for detailed error
- Test webhook with curl/Postman

## Development Tips

### View Logs

**Backend logs:**
```bash
npm run dev
# Watch terminal for console.log output
```

**Frontend logs:**
- Open browser DevTools (F12)
- Check Console tab for client-side logs
- Check Network tab for API requests

### Debug Tool Calls

Add logging in tool execute functions:

```typescript
execute: async ({ param }) => {
  console.log('Tool called with:', param);
  // ... tool logic
  console.log('Tool returning:', result);
  return result;
}
```

### Test Without Voice

For testing tool logic without voice:
1. Add console.log statements in tool execute functions
2. Check webhook logs in Layercode dashboard
3. Use the transcript console in the UI

## Performance Optimization

### For Production:

1. **Enable caching** for static assets
2. **Optimize images** if you add any
3. **Use environment-specific configs**
4. **Monitor API usage** and costs
5. **Implement rate limiting** on webhook endpoint

### Recommended Settings:

```typescript
// In route.ts
export const maxDuration = 300; // Already set
export const dynamic = 'force-dynamic'; // Already set
```

## Security Best Practices

1. **Never commit `.env.local`** to version control
2. **Use webhook signature verification** (already implemented)
3. **Implement rate limiting** for production
4. **Rotate API keys** regularly
5. **Use HTTPS** for webhook URLs
6. **Validate user inputs** in tools

## Getting Help

- **Layercode Docs**: https://docs.layercode.com
- **Layercode Dashboard**: https://dash.layercode.com
- **OpenAI Docs**: https://platform.openai.com/docs
- **Next.js Docs**: https://nextjs.org/docs

## Next Steps

Now that you have FitCoach running:

1. ✅ Test all four tools (log, suggest, calculate, form tips)
2. ✅ Customize the system prompt for your use case
3. ✅ Add more exercises to the database
4. ✅ Extend with additional tools (nutrition, programs, etc.)
5. ✅ Deploy to production
6. ✅ Share with users and gather feedback
7. ✅ Iterate and improve!

Enjoy your AI personal trainer! 💪🏋️‍♂️
