# AI Journal App - Copilot Instructions

## Architecture Overview

**Tech Stack**: Expo Router (React Native) + Sanity CMS + OpenAI SDK + Clerk Auth + Tamagui UI
- **Frontend**: Expo 54 with file-based routing (`app/` directory)
- **Backend**: Expo API Routes (`app/api/*+api.ts`) for serverless functions
- **CMS**: Sanity Studio (`sanity/` directory) with TypeGen for type safety
- **AI**: Vercel AI SDK v6 with OpenAI for structured outputs and streaming
- **Auth**: Clerk with Google SSO support
- **UI**: Tamagui v2 with Lucide icons

## Critical Dependency Configuration

### React Version Pinning (IMPORTANT!)
- React **must be pinned at 19.1.0** (no caret `^`) to match `react-native-renderer` bundled with React Native 0.81.5
- `.npmrc` has `legacy-peer-deps=true` to bypass peer dependency conflicts
- **Never upgrade React** without checking react-native compatibility
- See `package.json` overrides for `react-native-renderer: 19.1.2`

### Polyfills for React Native
- `pollyfill.js` provides required globals for AI SDK on native platforms
- Polyfills: `structuredClone`, `TextEncoderStream`, `TextDecoderStream`
- Imported at app entry point in `app/_layout.tsx`
- Required packages: `@ungap/structured-clone`, `@stardazed/streams-text-encoding`

### AI SDK v6 Patterns
```typescript
// ✅ CORRECT: Use generateText with Output.object() for structured data
import { generateText, Output } from "ai";
const result = await generateText({
  model: openai("gpt-4o"),
  output: Output.object({ schema: z.object({...}) }),
});
// Access via result.output (not result.object)

// ✅ CORRECT: Await convertToModelMessages (it's async in v6)
messages: await convertToModelMessages(messages),

// ❌ DEPRECATED: Don't use generateObject/streamObject
```

## Project Structure

```
app/
├── (app)/              # Protected routes (requires auth)
│   ├── (tabs)/        # Bottom tab navigation
│   ├── _layout.tsx    # Auth guard with Stack.Protected
│   ├── new-entry.tsx  # Journal creation
│   └── sign-in.tsx    # Clerk authentication
├── api/               # API routes (serverless functions)
│   ├── categorize+api.ts  # AI categorization endpoint
│   └── chat+api.ts        # Streaming chat with tools
└── _layout.tsx        # Root providers (Clerk, Tamagui, SafeArea)

lib/
├── sanity/            # Sanity queries and mutations
│   ├── client.ts      # Sanity client config
│   ├── categories.ts  # Category CRUD with TypeGen types
│   └── journal.ts     # Journal entry queries with GROQ
└── utils/
    └── generateAPIUrl.ts  # Platform-aware API URL generation

sanity/
├── schemaTypes/       # Sanity schema definitions
│   ├── journalEntry.tsx   # Portable Text + metadata
│   └── category.tsx       # Color-coded categories
└── sanity.config.ts   # Project: mr4948d6, Dataset: production
```

## Key Patterns & Conventions

### 1. Expo API Routes
- File naming: `{route}+api.ts` (e.g., `categorize+api.ts`)
- Export `POST`, `GET`, etc. as async functions
- Return `Response` or use helpers like `Response.json()`
- **Must handle auth**: Check `userId` from request body

```typescript
export async function POST(req: Request) {
  const { userId } = await req.json();
  if (!userId) return new Response("Unauthorized", { status: 401 });
  // ... logic
}
```

### 2. Sanity Integration
- **Use TypeGen types**: Import from `sanity/sanity.types.ts`
- **GROQ queries**: Define with `defineQuery()` for type inference
- **Access Sanity Studio**: Run `npm run dev` in `sanity/` directory
- **Environment variables**: Use `EXPO_PUBLIC_` prefix (see `.env.local`)

```typescript
import type { ALL_CATEGORIES_QUERYResult } from "../../sanity/sanity.types";
type Category = ALL_CATEGORIES_QUERYResult[0];

export const QUERY = defineQuery(`*[_type == "journalEntry"] {...}`);
const results = await sanityClient.fetch(QUERY);
```

### 3. Authentication Flow
- Clerk manages auth state (`useUser`, `useAuth`, `isSignedIn`)
- Protected routes wrapped with `<Stack.Protected guard={isSignedIn}>`
- Google SSO via `expo-auth-session` + `useSSO()` hook
- Token cache: `@clerk/clerk-expo/token-cache`

### 4. Streaming AI Responses
```typescript
// Server (app/api/chat+api.ts)
const result = streamText({
  model: openai("gpt-4o"),
  messages: await convertToModelMessages(messages),
  tools: { /* define tools */ },
});
return result.toUIMessageStreamResponse();

// Client (app/(app)/(tabs)/ai-chat.tsx)
const { messages, sendMessage } = useChat({
  transport: new DefaultChatTransport({
    fetch: expoFetch as typeof globalThis.fetch,
    api: generateAPIUrl("/api/chat"),
    body: async () => ({ userId: user?.id }),
  }),
});
```

### 5. Portable Text Rendering
- Use `@portabletext/react-native` for Sanity rich text
- Markdown display via `react-native-markdown-display`
- Images: Use `urlFor(source).width(800).url()` from `lib/sanity/client.ts`

### 6. Platform-Specific Rendering
- Check platform: `Platform.OS === "web"` for web-only features
- Clerk web components (`PricingTable`, `UserProfile`) only work on web platform
- Provide fallback UI for native platforms

```typescript
{Platform.OS === "web" ? (
  <PricingTable newSubscriptionRedirectUrl="..." />
) : (
  <View>
    <Text>Please use web version to manage subscription</Text>
  </View>
)}
```

### 7. Modal/Dialog Patterns
- Use `ModalContext` from `contexts/ModalContext.tsx` for alerts and dialogs
- Tamagui Dialog/AlertDialog components for consistent UI
- Context provides `showModal()` and `hideModal()` methods

```typescript
const { showModal } = useModal();
showModal({
  type: "alert",
  title: "Confirm Action",
  description: "Are you sure?",
  onConfirm: async () => { /* action */ },
});
```

### 8. Custom Hooks Pattern
- Custom hooks in `hooks/` directory for reusable logic
- Platform-specific variants (e.g., `use-color-scheme.ts` vs `use-color-scheme.web.ts`)
- Example: `use-streaks.ts` for journal streak calculations with Sanity data

```typescript
const { currentStreak, longestStreak, isActive, refreshStreaks } = useStreaks();
```

## Development Workflow

### Start Development
```bash
# Main app (from root)
npx expo start --clear  # Clear Metro bundler cache

# Sanity Studio (from sanity/ directory)
cd sanity && npm run dev
```

### Common Commands
```bash
npm run android         # Run on Android emulator
npm run ios            # Run on iOS simulator
npm run web            # Run in web browser
npm run lint           # ESLint check
```

### Environment Setup
Required in `.env.local`:
```bash
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
EXPO_PUBLIC_SANITY_PROJECT_ID=mr4948d6
EXPO_PUBLIC_SANITY_DATASET=production
EXPO_PUBLIC_SANITY_TOKEN=sk...
OPENAI_API_KEY=sk-...  # No EXPO_PUBLIC prefix (server-side only)
```

## Troubleshooting

### Metro Bundler Errors
- Clear cache: `npx expo start --clear`
- Check React version matches 19.1.0 exactly
- Verify all `react-native-*` packages match Expo SDK 54

### Missing Dependencies
- Always use `npm install` (legacy-peer-deps enabled in `.npmrc`)
- Common missing packages: `react-native-svg`, `expo-auth-session`, `@portabletext/react-native`

### API Route Issues
- API routes only work in dev/production, not in Expo Go
- Use `generateAPIUrl()` for platform-aware URLs (handles Expo's dynamic URLs)
- Check `userId` is passed from client to API routes

## AI Integration Specifics

### Categorization (app/api/categorize+api.ts)
- AI analyzes journal content and assigns/creates categories
- Prefers existing categories to avoid proliferation
- Uses `Output.object()` with Zod schema for structured output
- Returns `{ categoryId, categoryTitle, reasoning, action }`

### Chat Assistant (app/api/chat+api.ts)
- Proactive tool calling: AI fetches journal entries without explicit requests
- Tools: `getAllUserJournalEntries`, `getUserJournalEntries` (date-filtered)
- Context-aware: Knows current date/time for relative date calculations
- Therapeutic tone: Acts as journaling assistant and emotional support

## TypeScript Best Practices
- Use Sanity TypeGen types for all CMS data
- Type API responses explicitly
- Callback parameters need explicit types (due to strict mode)
```typescript
// ✅ CORRECT
entries.map((c: NonNullable<typeof entries[0]>) => c.title)

// ❌ WRONG (implicit any)
entries.map(c => c.title)
```
