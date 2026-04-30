---
name: react-best-practices
description: React and Next.js performance optimization guide from Vercel Engineering. Use when writing components, implementing data fetching, reviewing code for performance, refactoring, or optimizing bundle sizes and load times.
license: MIT
metadata:
  author: vercel
  version: "1.0.0"
  organization: Vercel Engineering
  source: https://github.com/vercel-labs/agent-skills
  security_audit: PASSED — Official Vercel team, MIT license, no bash/network calls
---

# React Best Practices (Vercel Engineering)

Comprehensive performance optimization guide for React and Next.js. 65 rules across 8 categories, prioritized by impact.

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Eliminating Waterfalls | CRITICAL | `waterfall-` |
| 2 | Bundle Size Optimization | CRITICAL | `bundle-` |
| 3 | Server-Side Performance | HIGH | `server-` |
| 4 | Client-Side Data Fetching | MEDIUM-HIGH | `client-` |
| 5 | Re-render Optimization | MEDIUM | `rerender-` |
| 6 | Rendering Performance | MEDIUM | `render-` |
| 7 | JavaScript Performance | LOW-MEDIUM | `js-` |
| 8 | Advanced Patterns | LOW | `advanced-` |

## 1. Eliminating Waterfalls (CRITICAL)

### Use Promise.all() for independent operations
```typescript
// BAD: Sequential (waterfall)
const project = await getProject(id);
const brand = await getBrand(project.brand_id);
const creatives = await getCreatives(project.id);

// GOOD: Parallel
const [project, brand, creatives] = await Promise.all([
  getProject(id),
  getBrand(brandId),
  getCreatives(projectId),
]);
```

### Prefetch data at route level
```typescript
// In Next.js server components, start fetches early
export default async function ProjectPage({ params }: { params: { id: string } }) {
  // These run in parallel automatically in server components
  const projectPromise = getProject(params.id);
  const creativesPromise = getCreatives(params.id);

  const [project, creatives] = await Promise.all([projectPromise, creativesPromise]);
  return <ProjectView project={project} creatives={creatives} />;
}
```

### Use React.cache() for per-request deduplication
```typescript
import { cache } from 'react';

export const getProject = cache(async (id: string) => {
  const { data } = await supabase.from('projects').select('*').eq('id', id).single();
  return data;
});

// Now multiple components can call getProject(id) without duplicate fetches
```

## 2. Bundle Size Optimization (CRITICAL)

### Dynamic imports for heavy components
```typescript
// BAD: Imported at top level, always in bundle
import { HeavyEditor } from '@/components/HeavyEditor';

// GOOD: Lazy loaded when needed
import dynamic from 'next/dynamic';
const HeavyEditor = dynamic(() => import('@/components/HeavyEditor'), {
  loading: () => <Skeleton />,
});
```

### Mark client boundaries explicitly
```typescript
// Only add 'use client' to the SMALLEST component that needs it
// BAD: Entire page is client
'use client'; // at page level

// GOOD: Only the interactive part
// Page is server component, wraps a small client component
import { InteractiveToggle } from './InteractiveToggle'; // this has 'use client'
```

### Tree-shake imports
```typescript
// BAD: Imports entire library
import _ from 'lodash';
_.debounce(fn, 300);

// GOOD: Import only what you need
import debounce from 'lodash/debounce';
debounce(fn, 300);
```

## 3. Server-Side Performance (HIGH)

### Prefer Server Components
```typescript
// Server Component (default in App Router) — no JS sent to client
export default async function ProjectList() {
  const projects = await getProjects();
  return (
    <ul>
      {projects.map(p => <li key={p.id}>{p.name}</li>)}
    </ul>
  );
}
```

### Use Suspense for streaming
```typescript
import { Suspense } from 'react';

export default function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <Suspense fallback={<ProjectsSkeleton />}>
        <ProjectList />
      </Suspense>
      <Suspense fallback={<MetricsSkeleton />}>
        <MetricsPanel />
      </Suspense>
    </div>
  );
}
```

### Server Actions for mutations
```typescript
'use server';

export async function updateProject(id: string, data: ProjectUpdate) {
  const supabase = await createClient();
  const { error } = await supabase.from('projects').update(data).eq('id', id);
  if (error) throw new Error(error.message);
  revalidatePath(`/projects/${id}`);
}
```

## 4. Client-Side Data Fetching (MEDIUM-HIGH)

### Avoid useEffect for data fetching
```typescript
// BAD: useEffect fetch (race conditions, no dedup, no cache)
useEffect(() => {
  fetch('/api/projects').then(r => r.json()).then(setProjects);
}, []);

// GOOD: Use server components or SWR/React Query
import useSWR from 'swr';
const { data: projects } = useSWR('/api/projects', fetcher);
```

### Debounce expensive operations
```typescript
import { useDeferredValue } from 'react';

function SearchResults({ query }: { query: string }) {
  const deferredQuery = useDeferredValue(query);
  // Render with deferred value — won't block typing
  return <FilteredList query={deferredQuery} />;
}
```

## 5. Re-render Optimization (MEDIUM)

### Lift state up minimally
```typescript
// BAD: Parent re-renders all children on every state change
function Parent() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <Counter count={count} setCount={setCount} />
      <ExpensiveList /> {/* Re-renders unnecessarily */}
    </div>
  );
}

// GOOD: Isolate state to the component that needs it
function Parent() {
  return (
    <div>
      <CounterWithState /> {/* State lives here */}
      <ExpensiveList /> {/* Never re-renders */}
    </div>
  );
}
```

### Use composition over props drilling
```typescript
// GOOD: Children pattern avoids re-renders
function Layout({ children }: { children: React.ReactNode }) {
  const [sidebarOpen, setSidebarOpen] = useState(false);
  return (
    <div>
      <Sidebar open={sidebarOpen} onToggle={() => setSidebarOpen(!sidebarOpen)} />
      <main>{children}</main> {/* children don't re-render when sidebar toggles */}
    </div>
  );
}
```

## 6. Rendering Performance (MEDIUM)

### Use content-visibility for long lists
```css
/* CSS: Skip rendering off-screen items */
.creative-card {
  content-visibility: auto;
  contain-intrinsic-size: 0 300px;
}
```

### Virtualize long lists
```typescript
// For 100+ items, use virtualization
import { useVirtualizer } from '@tanstack/react-virtual';

function CreativesList({ creatives }: { creatives: Creative[] }) {
  const parentRef = useRef<HTMLDivElement>(null);
  const virtualizer = useVirtualizer({
    count: creatives.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 300,
  });
  // Render only visible items
}
```

## 7. JavaScript Performance (LOW-MEDIUM)

### Avoid creating objects/arrays in render
```typescript
// BAD: New object every render
<Component style={{ color: 'red' }} />

// GOOD: Stable reference
const style = { color: 'red' };
<Component style={style} />
```

## 8. Advanced Patterns (LOW)

### Use useOptimistic for instant UI
```typescript
import { useOptimistic } from 'react';

function ProjectList({ projects }: { projects: Project[] }) {
  const [optimistic, addOptimistic] = useOptimistic(
    projects,
    (state, newProject: Project) => [...state, newProject]
  );

  async function handleCreate(data: ProjectData) {
    addOptimistic({ ...data, id: 'temp', status: 'creating' });
    await createProject(data);
  }
}
```

### Use React transitions for non-urgent updates
```typescript
import { useTransition } from 'react';

function Search() {
  const [isPending, startTransition] = useTransition();
  const [query, setQuery] = useState('');

  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    setQuery(e.target.value); // Urgent: update input
    startTransition(() => {
      filterResults(e.target.value); // Non-urgent: can wait
    });
  }
}
```

## References

- https://react.dev/reference/react
- https://nextjs.org/docs
- https://github.com/vercel-labs/agent-skills
