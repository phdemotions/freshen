# D8: Pattern Currency

> Detects deprecated coding patterns that have modern replacements in the detected stack. Old patterns aren't just ugly — they miss performance optimizations, type safety improvements, and framework-level features.

## What to Check

Based on the Stack Profile, scan for deprecated coding patterns specific to each detected framework/language. Reference `references/current-versions.md` for the full deprecated patterns table.

## Detection by Stack

### React / Next.js

**Grep patterns:**
```
class .* extends (React\.)?Component     # Class components
defaultProps\s*=                          # defaultProps on function components
React\.forwardRef                         # Unnecessary in React 19
React\.FC                                 # Prefer plain typed functions
useEffect.*fetch\(                        # Data fetching in useEffect
getServerSideProps|getStaticProps         # Pages Router patterns in App Router
import.*from.*next/router                 # Old router
import.*from.*next/head                   # Old head management
```

### Swift / SwiftUI

**Grep patterns:**
```
ObservableObject                          # Should be @Observable
@Published                                # Implicit with @Observable
@StateObject                              # Should be @State with @Observable
@ObservedObject                           # Should be direct property or @Bindable
@EnvironmentObject                        # Should be @Environment
\.environmentObject\(                     # Should be .environment()
DispatchQueue\.main                       # Should be @MainActor
DispatchQueue\.global                     # Should be Task/TaskGroup
NSPredicate                               # Should be #Predicate
NSSortDescriptor                          # Should be SortDescriptor
NavigationView                            # Should be NavigationStack/NavigationSplitView
```

### Python

**Grep patterns:**
```
os\.path\.join\(                          # Should be pathlib.Path
os\.path\.exists\(                        # Should be Path.exists()
\.format\(                                # Should be f-string
%s|%d|%f                                  # Old string formatting (in string context)
from typing import Optional               # Should be X | None
from typing import List|Dict|Tuple|Set   # Should be built-in types
import unittest                           # Consider pytest
```

### TypeScript

**Grep patterns:**
```
\benum\s+\w+                              # Consider as const / union types
\bnamespace\s+\w+                         # Should be ES modules
\/\/\/\s*<reference                       # Should be imports
:\s*any\b                                 # Should be unknown + narrowing
```

### General (All Stacks)

**Grep patterns:**
```
TODO|FIXME|HACK|XXX                       # Technical debt markers (count, don't fix)
console\.log\(                            # Debug statements left in (in non-debug code)
\.catch\(\s*\(\s*\)\s*=>                  # Empty error handlers
eslint-disable                            # Suppressed linting (count as smell)
@ts-ignore|@ts-expect-error              # Type suppression (count as smell)
```

## Severity Mapping

| Condition | Severity |
|---|---|
| Pattern that causes runtime issues in current framework version | **Critical** |
| Pattern that misses significant performance/safety improvements | **High** |
| Pattern that has a cleaner modern equivalent | **Medium** |
| Style-level preference (e.g., `React.FC` vs plain function) | **Low** |
| Technical debt markers (TODO/FIXME counts) | **Info** (report count, no severity) |

## Reporting

For each finding, report:
1. **File:line** — exact location
2. **Pattern** — what was found
3. **Replacement** — what it should be
4. **Why** — one sentence on why the modern pattern is better

Group findings by category (framework-specific, language-specific, general) and sort by severity.

## Notes

- Pattern detection via grep will have false positives (e.g., `Observable` in a different context) — the analysis step (Sonnet) should filter these
- Some deprecated patterns are used intentionally (e.g., `@EnvironmentObject` for backwards compatibility) — note the context
- Report counts of technical debt markers (TODO/FIXME) as informational, not as findings to fix
- For large codebases, sample the top 20 most-impactful findings rather than listing hundreds
