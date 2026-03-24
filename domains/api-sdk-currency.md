# D2: API & SDK Currency

> Detects deprecated SDK patterns and API usage. SDK breaking changes are high-impact — code that compiled yesterday can fail after a dependency update.

## What to Check

Scan imports, API calls, and client initialization patterns against known SDK migrations.

## Detection Patterns

### Anthropic SDK

```
# Old patterns (v0 / pre-Messages API)
anthropic.completions
anthropic.Completion
completion.create
Human: / Assistant:     # Old prompt format in code (not conversation)

# Check SDK version in package.json / requirements.txt
"@anthropic-ai/sdk": "0.x"
anthropic==0.x
```

**Current:** Messages API with `client.messages.create()`, tool use v2, streaming via `client.messages.stream()`.

### OpenAI SDK

```
# Old patterns (v0)
openai.ChatCompletion.create
openai.Completion.create
openai.ChatCompletion.acreate

# Check version
"openai": "0.x" or "openai": "^3."
openai==0.x
```

**Current:** `client.chat.completions.create()`, `client.responses.create()` (Responses API).

### Supabase

```
# Old patterns
createClient(url, key)     # Without SSR helpers
import { createClient } from '@supabase/supabase-js'  # In server components (should use @supabase/ssr)
supabase.auth.api          # Removed in v2
supabase.auth.session()    # Changed in v2
.from('table').select()    # Without schema() when using custom schemas
```

**Current:** `@supabase/ssr` for Next.js, `createBrowserClient()` / `createServerClient()` split.

### Next.js APIs

```
# Old patterns (Pages Router in App Router projects)
getServerSideProps
getStaticProps
getStaticPaths
getInitialProps
next/router              # Should be next/navigation in App Router
next/head                # Should be metadata export in App Router
```

**Current:** Server Components, Server Actions (`'use server'`), `next/navigation`, Metadata API.

## Severity Mapping

| Condition | Severity |
|---|---|
| SDK version with known breaking changes when updated | **Critical** |
| Deprecated API method that still works but will be removed | **High** |
| Old import path that redirects to new one | **Medium** |
| Deprecated pattern in test files only | **Low** |

## Fix Patterns

```
BEFORE: const completion = await anthropic.completions.create({ prompt: `\n\nHuman: ...` })
AFTER:  const message = await anthropic.messages.create({ model: "claude-sonnet-4-6", messages: [...] })

BEFORE: import { useRouter } from 'next/router'
AFTER:  import { useRouter } from 'next/navigation'

BEFORE: import { createClient } from '@supabase/supabase-js'  // in server component
AFTER:  import { createServerClient } from '@supabase/ssr'
```

## Notes

- Check both direct imports and re-exports from utility files
- Some projects intentionally pin old SDK versions for stability — flag but don't force
- When multiple SDK patterns are found, prioritize by runtime impact (will-break > deprecated-warning > style)
