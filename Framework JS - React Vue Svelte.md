# Framework JavaScript — React, Vue, Svelte & Perbandingan

> Dokumentasi framework JavaScript modern: konsep, syntax, ekosistem, dan kapan pakai yang mana.

## Daftar Isi

- [Overview Framework JS](#overview-framework-js)
- [React](#react)
  - [Konsep Inti](#react-konsep-inti)
  - [Hooks](#react-hooks)
  - [State Management](#react-state-management)
  - [React Ecosystem](#react-ecosystem)
- [Vue](#vue)
  - [Konsep Inti](#vue-konsep-inti)
  - [Composition API](#vue-composition-api)
  - [Vue Ecosystem](#vue-ecosystem)
- [Svelte](#svelte)
  - [Konsep Inti](#svelte-konsep-inti)
  - [Svelte 5 Runes](#svelte-5-runes)
  - [SvelteKit](#sveltekit)
- [Perbandingan Framework](#perbandingan-framework)
- [Kapan Pakai yang Mana?](#kapan-pakai-yang-mana)
- [Referensi](#referensi)

---

## Overview Framework JS

```
┌──────────────────────────────────────────────────────────────┐
│                  JAVASCRIPT FRAMEWORKS                        │
│                                                               │
│  React (Meta)        Vue (Evan You)      Svelte (Rich Harris) │
│  ─────────────       ─────────────       ─────────────────   │
│  Library             Framework           Compiler             │
│  Virtual DOM         Virtual DOM         No Virtual DOM       │
│  JSX                 Template + JSX      .svelte syntax       │
│  Huge ecosystem      Moderate ecosystem  Growing ecosystem    │
│  Most jobs           Popular in Asia     Rising star          │
│                                                               │
│  Next.js             Nuxt                SvelteKit            │
│  (Meta framework)    (Meta framework)    (Meta framework)     │
└──────────────────────────────────────────────────────────────┘
```

### Framework vs Library

```
Library (React):  "Saya panggil library kapan saya mau"
Framework (Vue):  "Saya ikuti aturan framework"

React = library untuk UI
Vue  = framework yang lebih opinionated
Svelte = compiler yang mengubah code jadi vanilla JS
```

---

## React

### React Konsep Inti

```jsx
// ── COMPONENT ──
// Functional component (modern approach)
function Welcome({ name, age }) {
    return <h1>Hello, {name}! You are {age}.</h1>;
}

// Arrow function
const Button = ({ children, onClick, variant = "primary" }) => {
    const base = "px-4 py-2 rounded-lg font-medium transition-colors";
    const styles = {
        primary: "bg-blue-500 hover:bg-blue-600 text-white",
        secondary: "bg-gray-200 hover:bg-gray-300 text-gray-900",
    };
    return (
        <button className={`${base} ${styles[variant]}`} onClick={onClick}>
            {children}
        </button>
    );
};

// ── JSX RULES ──
// 1. Return single root element (atau fragment)
function App() {
    return (
        <>  {/* Fragment — tidak render element tambahan */}
            <Header />
            <Main />
            <Footer />
        </>
    );
}

// 2. className, bukan class
<div className="container">

// 3. camelCased attributes
<div tabIndex="0" onClick={handler}>

// 4. Self-closing tags
<img src="photo.jpg" alt="Photo" />
<input type="text" />

// 5. Curly braces untuk JS expressions
<p>{user.name}</p>
<p>{items.length > 0 ? "Has items" : "Empty"}</p>

// 6. Conditional rendering
{isLoggedIn && <Dashboard />}
{isLoggedIn ? <Dashboard /> : <Login />}
{loading ? <Spinner /> : <Content />}

// 7. Lists dengan key
<ul>
    {items.map(item => (
        <li key={item.id}>{item.name}</li>
    ))}
</ul>
```

### React Hooks

```jsx
import { useState, useEffect, useContext, useReducer, useCallback, useMemo, useRef } from "react";

// ── useState ──
function Counter() {
    const [count, setCount] = useState(0);

    // Functional update (untuk update berdasarkan state lama)
    const increment = () => setCount(prev => prev + 1);
    const decrement = () => setCount(prev => prev - 1);
    const reset = () => setCount(0);

    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={increment}>+1</button>
            <button onClick={decrement}>-1</button>
            <button onClick={reset}>Reset</button>
        </div>
    );
}

// ── useEffect ──
function UserProfile({ userId }) {
    const [user, setUser] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    // Run setiap render
    useEffect(() => {
        console.log("Runs every render");
    });

    // Run sekali saat mount
    useEffect(() => {
        console.log("Runs once on mount");
    }, []);

    // Run saat userId berubah
    useEffect(() => {
        let cancelled = false;  // Cleanup flag

        async function fetchUser() {
            setLoading(true);
            try {
                const res = await fetch(`/api/users/${userId}`);
                const data = await res.json();
                if (!cancelled) {
                    setUser(data);
                    setError(null);
                }
            } catch (err) {
                if (!cancelled) setError(err.message);
            } finally {
                if (!cancelled) setLoading(false);
            }
        }

        fetchUser();

        // Cleanup function (run sebelum re-run atau unmount)
        return () => {
            cancelled = true;
        };
    }, [userId]);  // Dependency array

    if (loading) return <Spinner />;
    if (error) return <Error message={error} />;
    return <div>{user.name}</div>;
}

// ── useContext ──
const ThemeContext = React.createContext("light");

function App() {
    const [theme, setTheme] = useState("light");
    return (
        <ThemeContext.Provider value={{ theme, setTheme }}>
            <Header />
            <Main />
        </ThemeContext.Provider>
    );
}

function Header() {
    const { theme, setTheme } = useContext(ThemeContext);
    return (
        <header className={theme}>
            <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
                Toggle Theme
            </button>
        </header>
    );
}

// ── useReducer ──
const initialState = { count: 0, step: 1 };

function reducer(state, action) {
    switch (action.type) {
        case "increment":
            return { ...state, count: state.count + state.step };
        case "decrement":
            return { ...state, count: state.count - state.step };
        case "setStep":
            return { ...state, step: action.payload };
        case "reset":
            return initialState;
        default:
            return state;
    }
}

function Counter() {
    const [state, dispatch] = useReducer(reducer, initialState);

    return (
        <div>
            <p>Count: {state.count}</p>
            <p>Step: {state.step}</p>
            <button onClick={() => dispatch({ type: "increment" })}>+</button>
            <button onClick={() => dispatch({ type: "decrement" })}>-</button>
            <button onClick={() => dispatch({ type: "reset" })}>Reset</button>
            <input
                type="number"
                value={state.step}
                onChange={e => dispatch({ type: "setStep", payload: +e.target.value })}
            />
        </div>
    );
}

// ── useCallback ──
// Memoize function agar tidak re-created setiap render
const TodoList = ({ todos, onDelete }) => {
    return (
        <ul>
            {todos.map(todo => (
                <TodoItem key={todo.id} todo={todo} onDelete={onDelete} />
            ))}
        </ul>
    );
};

const TodoItem = React.memo(({ todo, onDelete }) => {
    return (
        <li>
            {todo.text}
            <button onClick={() => onDelete(todo.id)}>Delete</button>
        </li>
    );
});

function App() {
    const [todos, setTodos] = useState([]);

    // Tanpa useCallback — function baru setiap render → TodoItem re-render
    // const handleDelete = (id) => setTodos(todos.filter(t => t.id !== id));

    // Dengan useCallback — function sama selama todos tidak berubah
    const handleDelete = useCallback(
        (id) => setTodos(prev => prev.filter(t => t.id !== id)),
        []
    );

    return <TodoList todos={todos} onDelete={handleDelete} />;
}

// ── useMemo ──
// Memoize computed value
function ExpensiveComponent({ items, filter }) {
    const filteredItems = useMemo(() => {
        console.log("Filtering...");  // Hanya run saat items/filter berubah
        return items.filter(item =>
            item.name.toLowerCase().includes(filter.toLowerCase())
        );
    }, [items, filter]);

    return (
        <ul>
            {filteredItems.map(item => (
                <li key={item.id}>{item.name}</li>
            ))}
        </ul>
    );
}

// ── useRef ──
function TextInput() {
    const inputRef = useRef(null);
    const renderCount = useRef(0);

    renderCount.current += 1;

    const focus = () => inputRef.current.focus();

    return (
        <div>
            <input ref={inputRef} type="text" />
            <button onClick={focus}>Focus Input</button>
            <p>Rendered: {renderCount.current} times</p>
        </div>
    );
}

// ── CUSTOM HOOKS ──
function useLocalStorage(key, initialValue) {
    const [value, setValue] = useState(() => {
        try {
            const stored = localStorage.getItem(key);
            return stored ? JSON.parse(stored) : initialValue;
        } catch {
            return initialValue;
        }
    });

    useEffect(() => {
        localStorage.setItem(key, JSON.stringify(value));
    }, [key, value]);

    return [value, setValue];
}

function useFetch(url) {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        const controller = new AbortController();

        async function fetchData() {
            try {
                setLoading(true);
                const res = await fetch(url, { signal: controller.signal });
                const json = await res.json();
                setData(json);
                setError(null);
            } catch (err) {
                if (err.name !== "AbortError") {
                    setError(err.message);
                }
            } finally {
                setLoading(false);
            }
        }

        fetchData();
        return () => controller.abort();
    }, [url]);

    return { data, loading, error };
}

// Usage
function UserList() {
    const { data: users, loading, error } = useFetch("/api/users");

    if (loading) return <Spinner />;
    if (error) return <Error message={error} />;
    return (
        <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>
    );
}
```

### React State Management

```jsx
// ── Context API (built-in, untuk state kecil-sedang) ──
const AuthContext = createContext(null);

function AuthProvider({ children }) {
    const [user, setUser] = useState(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        const token = localStorage.getItem("token");
        if (token) {
            fetchUser(token).then(user => {
                setUser(user);
                setLoading(false);
            });
        } else {
            setLoading(false);
        }
    }, []);

    const login = async (email, password) => {
        const { user, token } = await api.login(email, password);
        localStorage.setItem("token", token);
        setUser(user);
    };

    const logout = () => {
        localStorage.removeItem("token");
        setUser(null);
    };

    return (
        <AuthContext.Provider value={{ user, loading, login, logout }}>
            {children}
        </AuthContext.Provider>
    );
}

// ── Zustand (recommended untuk state management) ──
// npm install zustand
import { create } from "zustand";
import { persist } from "zustand/middleware";

const useStore = create(
    persist(
        (set, get) => ({
            // State
            user: null,
            theme: "light",
            todos: [],

            // Actions
            setUser: (user) => set({ user }),
            setTheme: (theme) => set({ theme }),

            addTodo: (text) =>
                set(state => ({
                    todos: [...state.todos, { id: Date.now(), text, done: false }]
                })),

            toggleTodo: (id) =>
                set(state => ({
                    todos: state.todos.map(t =>
                        t.id === id ? { ...t, done: !t.done } : t
                    )
                })),

            removeTodo: (id) =>
                set(state => ({
                    todos: state.todos.filter(t => t.id !== id)
                })),

            // Computed (via get())
            get completedCount() {
                return get().todos.filter(t => t.done).length;
            },
        }),
        {
            name: "app-storage",  // localStorage key
            partialize: state => ({ theme: state.todos: state.todos }),  // Only persist these
        }
    )
);

// Usage in component
function TodoApp() {
    const todos = useStore(state => state.todos);
    const addTodo = useStore(state => state.addTodo);
    const toggleTodo = useStore(state => state.toggleTodo);
    const completedCount = useStore(state => state.completedCount);

    return (
        <div>
            <p>Completed: {completedCount}</p>
            {todos.map(todo => (
                <div key={todo.id}>
                    <input
                        type="checkbox"
                        checked={todo.done}
                        onChange={() => toggleTodo(todo.id)}
                    />
                    {todo.text}
                </div>
            ))}
        </div>
    );
}
```

### React Ecosystem

```
┌──────────────────────────────────────────────────────────────┐
│                    REACT ECOSYSTEM                            │
│                                                               │
│  META FRAMEWORK                                               │
│  ├── Next.js (SSR/SSG/ISR, App Router, API routes)           │
│  ├── Remix (SSR, nested routing, forms)                      │
│  └── TanStack Start (SSR, type-safe)                         │
│                                                               │
│  ROUTING                                                      │
│  ├── React Router (most popular)                             │
│  ├── TanStack Router (type-safe)                             │
│  └── Wouter (lightweight)                                    │
│                                                               │
│  STATE MANAGEMENT                                             │
│  ├── Zustand (simple, recommended)                           │
│  ├── Jotai (atomic)                                          │
│  ├── Redux Toolkit (enterprise)                              │
│  └── Valtio (proxy-based)                                    │
│                                                               │
│  DATA FETCHING                                                │
│  ├── TanStack Query (caching, sync)                          │
│  ├── SWR (stale-while-revalidate)                            │
│  └── Apollo Client (GraphQL)                                 │
│                                                               │
│  STYLING                                                      │
│  ├── Tailwind CSS (utility-first)                            │
│  ├── CSS Modules (scoped CSS)                                │
│  ├── Styled Components (CSS-in-JS)                           │
│  └── shadcn/ui (Tailwind components)                         │
│                                                               │
│  FORMS                                                        │
│  ├── React Hook Form (performant)                            │
│  ├── Formik (popular)                                        │
│  └── TanStack Form (type-safe)                               │
│                                                               │
│  ANIMATION                                                    │
│  ├── Framer Motion (declarative)                             │
│  ├── React Spring (physics-based)                            │
│  └── GSAP (professional)                                     │
│                                                               │
│  TESTING                                                      │
│  ├── Vitest (unit test)                                      │
│  ├── React Testing Library (component test)                  │
│  ├── Playwright (E2E)                                        │
│  └── Cypress (E2E)                                           │
└──────────────────────────────────────────────────────────────┘
```

---

## Vue

### Vue Konsep Inti

```vue
<!-- ── SINGLE FILE COMPONENT (SFC) ── -->
<script setup>
import { ref, computed, watch, onMounted } from "vue";

// Reactive state
const count = ref(0);
const name = ref("Vue");

// Computed
const doubled = computed(() => count.value * 2);

// Methods
const increment = () => count.value++;
const decrement = () => count.value--;

// Watch
watch(count, (newVal, oldVal) => {
    console.log(`Count: ${oldVal} → ${newVal}`);
});

// Lifecycle
onMounted(() => {
    console.log("Component mounted");
});
</script>

<template>
    <div class="counter">
        <h1>Hello, {{ name }}!</h1>
        <p>Count: {{ count }} (doubled: {{ doubled }})</p>
        <button @click="increment">+1</button>
        <button @click="decrement">-1</button>

        <!-- Conditional -->
        <p v-if="count > 5">High count!</p>
        <p v-else-if="count < 0">Negative!</p>
        <p v-else>Normal range</p>

        <!-- List -->
        <ul>
            <li v-for="item in items" :key="item.id">
                {{ item.name }}
            </li>
        </ul>

        <!-- Two-way binding -->
        <input v-model="name" placeholder="Enter name" />

        <!-- Class binding -->
        <div :class="{ active: count > 0, negative: count < 0 }">
            Styled div
        </div>

        <!-- Style binding -->
        <div :style="{ color: count > 0 ? 'green' : 'red' }">
            Dynamic color
        </div>
    </div>
</template>

<style scoped>
.counter { padding: 2rem; }
.active { background: green; }
.negative { background: red; }
</style>
```

### Vue Composition API

```vue
<script setup>
import { ref, reactive, computed, watch, watchEffect, onMounted, onUnmounted, provide, inject, toRefs } from "vue";

// ── ref vs reactive ──
// ref: primitive values, reassignable
const count = ref(0);
const name = ref("Vue");
count.value++;  // Access via .value

// reactive: objects, not reassignable
const state = reactive({
    count: 0,
    items: [],
    user: { name: "John", age: 30 }
});
state.count++;  // Direct access, no .value

// Destructure reactive tanpa lose reactivity
const { count: stateCount, user } = toRefs(state);

// ── computed ──
const doubled = computed(() => count.value * 2);
const fullName = computed({
    get: () => `${state.user.firstName} ${state.user.lastName}`,
    set: (val) => {
        const [first, last] = val.split(" ");
        state.user.firstName = first;
        state.user.lastName = last;
    }
});

// ── watch ──
// Watch single ref
watch(count, (newVal, oldVal) => {
    console.log(`count: ${oldVal} → ${newVal}`);
});

// Watch multiple sources
watch([count, name], ([newCount, newName]) => {
    console.log(newCount, newName);
});

// Watch reactive property
watch(() => state.count, (val) => {
    console.log(`state.count: ${val}`);
});

// Deep watch
watch(() => state.items, (val) => {
    console.log("items changed");
}, { deep: true });

// Immediate
watch(count, (val) => {
    console.log(`count is ${val}`);
}, { immediate: true });

// ── watchEffect ──
// Auto-track dependencies, run immediately
watchEffect(() => {
    console.log(`count is ${count.value}, name is ${name.value}`);
});

// Cleanup
watchEffect((onCleanup) => {
    const timer = setInterval(() => {}, 1000);
    onCleanup(() => clearInterval(timer));
});

// ── Lifecycle Hooks ──
onMounted(() => {
    console.log("mounted");
    fetchData();
});

onUnmounted(() => {
    console.log("unmounted");
    // Cleanup
});

// ── Provide / Inject ──
// Parent
const theme = ref("dark");
provide("theme", theme);
provide("setTheme", (val) => theme.value = val);

// Child (any depth)
const theme = inject("theme", "light");  // Default value
const setTheme = inject("setTheme");

// ── Composables (Custom Hooks equivalent) ── -->
</script>
```

```js
// composables/useFetch.js
import { ref, watchEffect } from "vue";

export function useFetch(url) {
    const data = ref(null);
    const loading = ref(true);
    const error = ref(null);

    watchEffect(async (onCleanup) => {
        const controller = new AbortController();

        try {
            loading.value = true;
            const res = await fetch(url.value || url, {
                signal: controller.signal
            });
            data.value = await res.json();
            error.value = null;
        } catch (err) {
            if (err.name !== "AbortError") {
                error.value = err.message;
            }
        } finally {
            loading.value = false;
        }

        onCleanup(() => controller.abort());
    });

    return { data, loading, error };
}

// composables/useLocalStorage.js
import { ref, watch } from "vue";

export function useLocalStorage(key, defaultValue) {
    const stored = localStorage.getItem(key);
    const data = ref(stored ? JSON.parse(stored) : defaultValue);

    watch(data, (val) => {
        localStorage.setItem(key, JSON.stringify(val));
    }, { deep: true });

    return data;
}

// Usage in component
// const { data, loading, error } = useFetch("/api/users");
// const todos = useLocalStorage("todos", []);
```

### Vue Ecosystem

```
┌──────────────────────────────────────────────────────────────┐
│                     VUE ECOSYSTEM                             │
│                                                               │
│  META FRAMEWORK                                               │
│  ├── Nuxt (SSR/SSG, file-based routing, auto-imports)        │
│  └── Quasar (cross-platform: web, mobile, desktop)          │
│                                                               │
│  ROUTING                                                      │
│  └── Vue Router (official)                                   │
│                                                               │
│  STATE MANAGEMENT                                             │
│  ├── Pinia (official, recommended)                           │
│  └── Vuex (legacy)                                           │
│                                                               │
│  COMPONENT LIBRARIES                                          │
│  ├── Vuetify (Material Design)                               │
│  ├── PrimeVue (comprehensive)                                │
│  ├── Element Plus (enterprise)                               │
│  ├── Naive UI (TypeScript-first)                             │
│  ├── Ant Design Vue                                          │
│  └── shadcn-vue                                              │
│                                                               │
│  FORMS                                                        │
│  ├── VeeValidate (validation)                                │
│  └── FormKit (form builder)                                  │
│                                                               │
│  TESTING                                                      │
│  ├── Vitest (unit)                                           │
│  ├── Vue Test Utils (component)                              │
│  └── Cypress / Playwright (E2E)                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Svelte

### Svelte Konsep Inti

```svelte
<!-- ── BASIC COMPONENT ── -->
<script>
    // Reactive variables — langsung assign, no .value
    let count = 0;
    let name = "Svelte";

    // Reactive declaration ($:)
    $: doubled = count * 2;
    $: if (count > 5) console.log("High count!");

    // Functions
    function increment() {
        count += 1;
    }

    function decrement() {
        count -= 1;
    }

    // Props
    export let title = "Default Title";
    export let max = 10;
</script>

<div class="counter">
    <h1>{title}</h1>
    <p>Hello, {name}!</p>
    <p>Count: {count} (doubled: {doubled})</p>

    <button on:click={increment}>+1</button>
    <button on:click={decrement}>-1</button>

    <!-- Conditional -->
    {#if count > 5}
        <p class="high">High count!</p>
    {:else if count < 0}
        <p class="negative">Negative!</p>
    {:else}
        <p>Normal range</p>
    {/if}

    <!-- Loop -->
    <ul>
        {#each items as item (item.id)}
            <li>{item.name}</li>
        {:else}
            <li>No items</li>
        {/each}
    </ul>

    <!-- Await -->
    {#await fetchData()}
        <p>Loading...</p>
    {:then data}
        <p>{data}</p>
    {:catch error}
        <p class="error">{error.message}</p>
    {/await}

    <!-- Two-way binding -->
    <input bind:value={name} placeholder="Enter name" />

    <!-- Event modifiers -->
    <button on:click|once={handler}>Click once</button>
    <form on:submit|preventDefault={handleSubmit}>
</div>

<style>
    /* Scoped by default! No CSS conflicts */
    .counter { padding: 2rem; }
    .high { color: green; }
    .negative { color: red; }
    .error { color: red; }
</style>
```

### Svelte 5 Runes

```svelte
<!-- ── SVELTE 5 RUNES (Modern) ── -->
<script>
    // $state — reactive state
    let count = $state(0);
    let items = $state([]);
    let user = $state({ name: "John", age: 30 });

    // $derived — computed value
    let doubled = $derived(count * 2);
    let filtered = $derived(
        items.filter(i => i.name.includes(searchTerm))
    );

    // $effect — side effects
    $effect(() => {
        console.log(`Count changed: ${count}`);
        return () => console.log("Cleanup");
    });

    // $props — component props
    let { title = "Default", max = 10, onSubmit } = $props();

    // $bindable — two-way bindable props
    let { value = $bindable("") } = $props();

    // $state.snapshot — get non-reactive copy
    const plain = $state.snapshot(user);

    // $state.frozen — immutable reactive state
    const config = $state.frozen({ apiUrl: "https://api.example.com" });
</script>

<div>
    <h1>{title}</h1>
    <p>{count} × 2 = {doubled}</p>
    <button onclick={() => count++}>+1</button>
</div>
```

### SvelteKit

```bash
# Create SvelteKit project
npx sv create my-app
cd my-app
npm install
npm run dev
```

```
my-app/
├── src/
│   ├── lib/              # Shared components, utilities
│   │   ├── components/
│   │   └── utils/
│   ├── routes/           # File-based routing
│   │   ├── +layout.svelte
│   │   ├── +page.svelte
│   │   ├── about/
│   │   │   └── +page.svelte
│   │   ├── blog/
│   │   │   ├── +page.svelte
│   │   │   └── [slug]/
│   │   │       └── +page.svelte
│   │   └── api/
│   │       └── users/
│   │           └── +server.ts
│   ├── app.html          # HTML template
│   └── app.css           # Global styles
├── static/               # Static assets
├── svelte.config.js
└── vite.config.js
```

```svelte
<!-- src/routes/+page.svelte -->
<script>
    import { onMount } from "svelte";

    let users = $state([]);
    let loading = $state(true);

    onMount(async () => {
        const res = await fetch("/api/users");
        users = await res.json();
        loading = false;
    });
</script>

{#if loading}
    <p>Loading...</p>
{:else}
    <ul>
        {#each users as user}
            <li>{user.name}</li>
        {/each}
    </ul>
{/if}
```

```ts
// src/routes/api/users/+server.ts
import { json } from "@sveltejs/kit";
import type { RequestHandler } from "./$types";

export const GET: RequestHandler = async () => {
    const users = await db.query("SELECT * FROM users");
    return json(users);
};

export const POST: RequestHandler = async ({ request }) => {
    const data = await request.json();
    const user = await db.createUser(data);
    return json(user, { status: 201 });
};
```

```svelte
<!-- src/routes/blog/[slug]/+page.svelte -->
<script>
    let { data } = $props();
    // data.post loaded via load function
</script>

<article>
    <h1>{data.post.title}</h1>
    <div>{@html data.post.content}</div>
</article>
```

```ts
// src/routes/blog/[slug]/+page.ts (load function)
import type { PageLoad } from "./$types";

export const load: PageLoad = async ({ params, fetch }) => {
    const res = await fetch(`/api/posts/${params.slug}`);
    const post = await res.json();
    return { post };
};
```

---

## Perbandingan Framework

### Syntax Comparison

```jsx
// ── REACT ──
function Counter() {
    const [count, setCount] = useState(0);
    return (
        <div>
            <p>{count}</p>
            <button onClick={() => setCount(c => c + 1)}>+1</button>
        </div>
    );
}
```

```vue
<!-- ── VUE ── -->
<script setup>
import { ref } from "vue";
const count = ref(0);
</script>
<template>
    <div>
        <p>{{ count }}</p>
        <button @click="count++">+1</button>
    </div>
</template>
```

```svelte
<!-- ── SVELTE ── -->
<script>
    let count = 0;
</script>
<div>
    <p>{count}</p>
    <button on:click={() => count++}>+1</button>
</div>
```

### Detailed Comparison

| Aspek | React | Vue | Svelte |
|---|---|---|---|
| **Type** | Library | Framework | Compiler |
| **Rendering** | Virtual DOM | Virtual DOM | Compile-time (no VDOM) |
| **Syntax** | JSX | Template + JSX | HTML + runes |
| **Learning curve** | Medium | Low-Medium | Low |
| **Bundle size** | ~40KB | ~33KB | ~5KB (smallest) |
| **Performance** | Good | Good | Best (no runtime overhead) |
| **State** | useState/ref | ref/reactive | $state rune |
| **Side effects** | useEffect | watch/watchEffect | $effect |
| **Computed** | useMemo | computed | $derived |
| **Ecosystem** | Largest | Large | Growing |
| **Jobs** | Most | Moderate | Growing |
| **Meta framework** | Next.js | Nuxt | SvelteKit |
| **Mobile** | React Native | NativeScript/Capacitor | Capacitor |
| **SSR** | Next.js | Nuxt | SvelteKit |
| **TypeScript** | Excellent | Good (Vue 3 better) | Good (Svelte 5 better) |
| **Corporate** | Meta | Independent (community) | Vercel |
| **First release** | 2013 | 2014 | 2016 |

### Performance Benchmark (approximate)

```
Bundle Size (hello world):
  React:    ~40KB (React + ReactDOM)
  Vue:      ~33KB
  Svelte:   ~5KB (compiler output, no runtime)

Runtime Performance:
  Svelte    ████████████████████ Fastest (no VDOM diffing)
  Vue       ████████████████░░░░ Good (optimized VDOM)
  React     ███████████████░░░░░ Good (VDOM + reconciliation)

Memory Usage:
  Svelte    ████████████████████ Lowest (no runtime)
  Vue       ████████████████░░░░ Medium
  React     ███████████████░░░░░ Higher (VDOM tree)

Note: Untuk kebanyakan app, perbedaan performance tidak terasa.
      Pilih berdasarkan developer experience & ekosistem.
```

---

## Kapan Pakai yang Mana?

```
┌──────────────────────────────────────────────────────────────┐
│              KAPAN PAKAI YANG MANA?                           │
│                                                               │
│  PAKAI REACT KALAU:                                          │
│  ✅ Butuh banyak library & tools                             │
│  ✅ Tim udah familiar dengan React                           │
│  ✅ Butuh React Native untuk mobile                          │
│  ✅ Butuh banyak job opportunities                           │
│  ✅ Enterprise / large team                                  │
│  ✅ Butuh ekosistem paling matang                            │
│                                                               │
│  PAKAI VUE KALAU:                                            │
│  ✅ Ingin learning curve paling rendah                       │
│  ✅ Tim kecil-menengah                                       │
│  ✅ Ingin framework yang lebih "batteries included"          │
│  ✅ Migrasi dari jQuery / legacy (progressive)               │
│  ✅ Suka template syntax (mirip HTML)                        │
│  ✅ Butuh Nuxt untuk SSR                                     │
│                                                               │
│  PAKAI SVELTE KALAU:                                         │
│  ✅ Ingin performa terbaik                                   │
│  ✅ Ingin bundle size paling kecil                           │
│  ✅ Suka write less code                                     │
│  ✅ Personal project / startup                               │
│  ✅ Ingin reactivity tanpa boilerplate                       │
│  ✅ Suka compile-time approach                               │
│                                                               │
│  PAKAI NEXT.JS (React) KALAU:                                │
│  ✅ Butuh SEO-friendly (SSR/SSG)                             │
│  ✅ Full-stack app dengan API routes                         │
│  ✅ Butuh ISR (Incremental Static Regeneration)              │
│  ✅ E-commerce, marketing site, blog                         │
│                                                               │
│  PAKAI NUXT (Vue) KALAU:                                     │
│  ✅ Butuh SSR dengan Vue                                     │
│  ✅ Auto-imports & file-based routing                        │
│  ✅ Content-heavy sites                                      │
│                                                               │
│  PAKAI SVELTEKIT KALAU:                                      │
│  ✅ Ingin full-stack dengan Svelte                           │
│  ✅ Performance-critical app                                 │
│  ✅ Static site + dynamic routes                             │
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **React:** https://react.dev
- **Vue:** https://vuejs.org
- **Svelte:** https://svelte.dev
- **Next.js:** https://nextjs.org
- **Nuxt:** https://nuxt.com
- **SvelteKit:** https://kit.svelte.dev
- **State of JS Survey:** https://stateofjs.com — Framework popularity data
- **npm trends:** https://npmtrends.com — Download comparison

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
