# React — Panduan Lengkap

> Dokumentasi React mendalam: fundamental, patterns, performa, testing, dan best practices.

## Daftar Isi

- [Fundamental](#fundamental)
  - [JSX](#jsx)
  - [Components & Props](#components--props)
  - [State & Lifecycle](#state--lifecycle)
- [Hooks Deep Dive](#hooks-deep-dive)
  - [useState](#usestate)
  - [useEffect](#useeffect)
  - [useContext](#usecontext)
  - [useReducer](#usereducer)
  - [useMemo & useCallback](#usememo--usecallback)
  - [useref](#useref)
  - [Custom Hooks](#custom-hooks)
- [Advanced Patterns](#advanced-patterns)
  - [Compound Components](#compound-components)
  - [Render Props](#render-props)
  - [Higher Order Components](#higher-order-components)
  - [Provider Pattern](#provider-pattern)
- [State Management](#state-management)
  - [Context API](#context-api)
  - [Zustand](#zustand)
  - [Redux Toolkit](#redux-toolkit)
  - [Jotai](#jotai)
- [Data Fetching](#data-fetching)
  - [TanStack Query](#tanstack-query)
  - [SWR](#swr)
- [Performance](#performance)
  - [React.memo](#reactmemo)
  - [Code Splitting](#code-splitting)
  - [Virtualization](#virtualization)
  - [Profiling](#profiling)
- [Forms](#forms)
  - [Controlled Components](#controlled-components)
  - [React Hook Form](#react-hook-form)
- [Routing](#routing)
  - [React Router](#react-router)
- [Testing](#testing)
  - [Vitest + RTL](#vitest--rtl)
  - [Playwright E2E](#playwright-e2e)
- [React + TypeScript](#react--typescript)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Fundamental

### JSX

```jsx
// JSX = JavaScript XML — syntax extension yang mirip HTML
const element = <h1>Hello, world!</h1>;

// JSX expression — bisa pakai {} untuk JS
const name = "John";
const element = <h1>Hello, {name}</h1>;
const element2 = <p>Total: {price * quantity}</p>;

// JSX attributes — pakai camelCase
<img src={user.avatar} alt={user.name} tabIndex="0" className="avatar" />

// JSX wajib punya single root element
// Pakai Fragment untuk avoid extra DOM node
return (
    <>
        <Header />
        <Main />
        <Footer />
    </>
);

// Conditional rendering
function Greeting({ isLoggedIn }) {
    // Ternary
    return <div>{isLoggedIn ? <Dashboard /> : <Login />}</div>;

    // Short-circuit (&&)
    return <div>{isLoggedIn && <Dashboard />}</div>;

    // Early return
    if (!isLoggedIn) return <Login />;
    return <Dashboard />;
}

// Lists
function TodoList({ todos }) {
    return (
        <ul>
            {todos.map(todo => (
                <li key={todo.id}>{todo.text}</li>
                // ⚠️ key harus unique & stable
                // ❌ Jangan pakai index sebagai key kalau list bisa berubah
            ))}
        </ul>
    );
}

// Spread props
function Button(props) {
    return <button className="btn" {...props} />;
}

// Children
function Card({ title, children }) {
    return (
        <div class="card">
            <h2>{title}</h2>
            <div class="content">{children}</div>
        </div>
    );
}

// Render nothing
function Banner({ show }) {
    if (!show) return null;   // return null
    return <div>Banner</div>;
}
```

### Components & Props

```jsx
// ── FUNCTION COMPONENT (standard) ──
function Welcome({ name, role = "user" }) {
    return <h1>Hello, {name} ({role})</h1>;
}

// ── PROPS DESTRUCTURING ──
function UserCard({ id, name, email, avatar, onEdit, children }) {
    return (
        <div className="user-card">
            <img src={avatar} alt={name} />
            <h3>{name}</h3>
            <p>{email}</p>
            <button onClick={() => onEdit(id)}>Edit</button>
            {children}
        </div>
    );
}

// ── DEFAULT PROPS (via destructuring default) ──
function Button({ variant = "primary", size = "md", children, ...rest }) {
    return (
        <button className={`btn btn-${variant} btn-${size}`} {...rest}>
            {children}
        </button>
    );
}

// ── COMPOSITION ──
function App() {
    return (
        <Page>
            <Header />
            <Sidebar>
                <Navigation />
                <UserProfile />
            </Sidebar>
            <Main>
                <Dashboard>
                    <Stats />
                    <Chart />
                </Dashboard>
            </Main>
        </Page>
    );
}

// ── PROP TYPES (runtime check, optional untuk JS) ──
import PropTypes from "prop-types";

UserCard.propTypes = {
    id: PropTypes.number.isRequired,
    name: PropTypes.string.isRequired,
    email: PropTypes.string,
    avatar: PropTypes.string,
    onEdit: PropTypes.func,
    isActive: PropTypes.bool,
    role: PropTypes.oneOf(["admin", "user", "guest"]),
    metadata: PropTypes.shape({
        createdAt: PropTypes.string,
        lastLogin: PropTypes.string,
    }),
    tags: PropTypes.arrayOf(PropTypes.string),
};
```

### State & Lifecycle

```jsx
function App() {
    // State = data yang bisa berubah dan trigger re-render
    const [user, setUser] = useState(null);
    const [count, setCount] = useState(0);

    // Lifecycle via useEffect
    // Mount (run sekali)
    useEffect(() => {
        console.log("Component mounted");
    }, []);

    // Update (run saat count berubah)
    useEffect(() => {
        console.log(`Count changed: ${count}`);
    }, [count]);

    // Unmount (cleanup)
    useEffect(() => {
        const timer = setInterval(() => {}, 1000);
        return () => clearInterval(timer);  // Cleanup
    }, []);

    return <div>{count}</div>;
}
```

---

## Hooks Deep Dive

### useState

```jsx
function Counter() {
    // Basic
    const [count, setCount] = useState(0);

    // Functional update (berdasarkan state lama)
    const increment = () => setCount(prev => prev + 1);
    const decrement = () => setCount(prev => prev - 1);

    // Lazy initialization (expensive computation)
    const [data, setData] = useState(() => {
        const initial = localStorage.getItem("data");
        return initial ? JSON.parse(initial) : [];
    });

    // Object state — spread untuk update partial
    const [form, setForm] = useState({ name: "", email: "", role: "user" });

    // ❌ Jangan langsung mutate
    // form.name = "John";

    // ✅ Spread + override
    setForm(prev => ({ ...prev, name: "John" }));

    // Array state
    const [items, setItems] = useState([]);

    setItems(prev => [...prev, newItem]);         // Add
    setItems(prev => prev.filter(i => i.id !== id)); // Remove
    setItems(prev => prev.map(i =>
        i.id === id ? { ...i, done: !i.done } : i
    ));                                            // Update
}
```

### useEffect

```jsx
// ── BASIC PATTERNS ──

// Fetch data
function UserProfile({ userId }) {
    const [user, setUser] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        let cancelled = false;

        async function fetchUser() {
            try {
                setLoading(true);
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
        return () => { cancelled = true; };
    }, [userId]);

    if (loading) return <Spinner />;
    if (error) return <Error message={error} />;
    return <div>{user?.name}</div>;
}

// Subscribe / Event listener
function WindowWidth() {
    const [width, setWidth] = useState(window.innerWidth);

    useEffect(() => {
        const handleResize = () => setWidth(window.innerWidth);
        window.addEventListener("resize", handleResize);
        return () => window.removeEventListener("resize", handleResize);
    }, []);

    return <p>Window width: {width}px</p>;
}

// Document title
function Page({ title }) {
    useEffect(() => {
        document.title = title;
        return () => { document.title = "My App"; };
    }, [title]);
}

// ⚠️ COMMON MISTAKES
function BadComponent({ id }) {
    // ❌ Infinite loop — setState tanpa dependency
    useEffect(() => {
        setCount(count + 1);
    });  // No dependency array — run every render!

    // ❌ Stale closure
    useEffect(() => {
        const timer = setInterval(() => {
            console.log(count);  // Always 0! Closure captures initial value
        }, 1000);
        return () => clearInterval(timer);
    }, []);  // count not in deps

    // ✅ Fix: use functional update or include in deps
    useEffect(() => {
        const timer = setInterval(() => {
            setCount(prev => prev + 1);  // ✅ Always latest
        }, 1000);
        return () => clearInterval(timer);
    }, []);
}

// ⚠️ useEffect bukan untuk derived state
function BadDerive({ items }) {
    // ❌ Jangan pakai useEffect untuk derived state
    const [total, setTotal] = useState(0);
    useEffect(() => {
        setTotal(items.reduce((s, i) => s + i.price, 0));
    }, [items]);

    // ✅ Langsung compute
    const total = items.reduce((s, i) => s + i.price, 0);
}
```

### useContext

```jsx
// ── CREATE CONTEXT ──
const ThemeContext = React.createContext(null);
const AuthContext = React.createContext(null);

// ── PROVIDER ──
function App() {
    const [theme, setTheme] = useState("light");
    const [user, setUser] = useState(null);

    const authValue = useMemo(() => ({
        user,
        login: (userData) => setUser(userData),
        logout: () => setUser(null),
        isAuthenticated: !!user,
    }), [user]);

    return (
        <AuthContext.Provider value={authValue}>
            <ThemeContext.Provider value={{ theme, setTheme }}>
                <Layout />
            </ThemeContext.Provider>
        </AuthContext.Provider>
    );
}

// ── CONSUMER (via useContext) ──
function Header() {
    const { user, logout, isAuthenticated } = useContext(AuthContext);
    const { theme, setTheme } = useContext(ThemeContext);

    return (
        <header>
            <button onClick={() => setTheme(t => t === "light" ? "dark" : "light")}>
                {theme === "light" ? "🌙" : "☀️"}
            </button>
            {isAuthenticated ? (
                <>
                    <span>Hello, {user.name}</span>
                    <button onClick={logout}>Logout</button>
                </>
            ) : (
                <LoginButton />
            )}
        </header>
    );
}

// ── CUSTOM HOOK untuk context ──
function useAuth() {
    const context = useContext(AuthContext);
    if (!context) {
        throw new Error("useAuth must be used within AuthProvider");
    }
    return context;
}

function useTheme() {
    const context = useContext(ThemeContext);
    if (!context) {
        throw new Error("useTheme must be used within ThemeProvider");
    }
    return context;
}
```

### useReducer

```jsx
// ── PATTERN: useReducer untuk complex state ──
const initialState = {
    items: [],
    loading: false,
    error: null,
    filter: "all",   // "all" | "active" | "completed"
    searchTerm: "",
};

function reducer(state, action) {
    switch (action.type) {
        case "FETCH_START":
            return { ...state, loading: true, error: null };
        case "FETCH_SUCCESS":
            return { ...state, loading: false, items: action.payload };
        case "FETCH_ERROR":
            return { ...state, loading: false, error: action.payload };
        case "ADD_ITEM":
            return { ...state, items: [...state.items, action.payload] };
        case "TOGGLE_ITEM":
            return {
                ...state,
                items: state.items.map(i =>
                    i.id === action.payload ? { ...i, done: !i.done } : i
                )
            };
        case "REMOVE_ITEM":
            return {
                ...state,
                items: state.items.filter(i => i.id !== action.payload)
            };
        case "SET_FILTER":
            return { ...state, filter: action.payload };
        case "SET_SEARCH":
            return { ...state, searchTerm: action.payload };
        case "CLEAR_COMPLETED":
            return { ...state, items: state.items.filter(i => !i.done) };
        default:
            return state;
    }
}

function TodoApp() {
    const [state, dispatch] = useReducer(reducer, initialState);

    // Derived state
    const filteredItems = useMemo(() => {
        let items = state.items;
        if (state.filter === "active") items = items.filter(i => !i.done);
        if (state.filter === "completed") items = items.filter(i => i.done);
        if (state.searchTerm) {
            items = items.filter(i =>
                i.text.toLowerCase().includes(state.searchTerm.toLowerCase())
            );
        }
        return items;
    }, [state.items, state.filter, state.searchTerm]);

    return (
        <div>
            <SearchBar
                value={state.searchTerm}
                onChange={e => dispatch({ type: "SET_SEARCH", payload: e.target.value })}
            />
            <TodoInput onAdd={text =>
                dispatch({ type: "ADD_ITEM", payload: { id: Date.now(), text, done: false } })
            } />
            <FilterBar
                filter={state.filter}
                onFilter={f => dispatch({ type: "SET_FILTER", payload: f })}
            />
            <TodoList
                items={filteredItems}
                onToggle={id => dispatch({ type: "TOGGLE_ITEM", payload: id })}
                onRemove={id => dispatch({ type: "REMOVE_ITEM", payload: id })}
            />
        </div>
    );
}
```

### useMemo & useCallback

```jsx
// ── useMemo: memoize computed VALUE ──
function ExpensiveComponent({ items, filter }) {
    // Tanpa useMemo — re-compute setiap render
    // Dengan useMemo — re-compute hanya saat items/filter berubah
    const filteredItems = useMemo(() => {
        console.log("Computing filtered items...");
        return items
            .filter(item => item.category === filter)
            .sort((a, b) => a.name.localeCompare(b.name));
    }, [items, filter]);

    const totalPrice = useMemo(() => {
        return filteredItems.reduce((sum, item) => sum + item.price, 0);
    }, [filteredItems]);

    return (
        <div>
            <p>Total: ${totalPrice}</p>
            {filteredItems.map(item => (
                <ItemCard key={item.id} item={item} />
            ))}
        </div>
    );
}

// ── useCallback: memoize FUNCTION ──
function Parent() {
    const [count, setCount] = useState(0);
    const [items, setItems] = useState([]);

    // Tanpa useCallback — function baru setiap render
    // Child menerima prop baru → re-render (walaupun memo'd)

    // ✅ Dengan useCallback — function reference sama
    const handleDelete = useCallback((id) => {
        setItems(prev => prev.filter(item => item.id !== id));
    }, []);  // No deps → function stabil

    const handleUpdate = useCallback((id, data) => {
        setItems(prev => prev.map(item =>
            item.id === id ? { ...item, ...data } : item
        ));
    }, []);

    return (
        <div>
            <button onClick={() => setCount(c => c + 1)}>
                Count: {count}
            </button>
            {items.map(item => (
                <MemoizedItem
                    key={item.id}
                    item={item}
                    onDelete={handleDelete}
                    onUpdate={handleUpdate}
                />
            ))}
        </div>
    );
}

const MemoizedItem = React.memo(({ item, onDelete, onUpdate }) => {
    console.log("Item render:", item.id);
    return <ItemCard item={item} onDelete={onDelete} onUpdate={onUpdate} />;
});

// ⚠️ KAPAN JANGAN PAKAI:
// 1. Computed value yang cheap (simple math, string ops)
// 2. Component yang selalu re-render anyway
// 3. Over-optimizing — premature optimization is evil
// 4. useEffect dependencies — pikir dulu, useMemo bisa jadi "lie"
```

### useRef

```jsx
function TextInputWithFocus() {
    // DOM reference
    const inputRef = useRef(null);

    // ⚠️ Jangan pakai useRef sebagai state tambahan
    // useRef tidak trigger re-render

    const focus = () => inputRef.current.focus();

    return (
        <>
            <input ref={inputRef} type="text" />
            <button onClick={focus}>Focus</button>
        </>
    );
}

// ── PREVIOUS VALUE ──
function Counter() {
    const [count, setCount] = useState(0);
    const prevCount = useRef(count);

    useEffect(() => {
        prevCount.current = count;
    }, [count]);

    return (
        <div>
            <p>Current: {count}, Previous: {prevCount.current}</p>
        </div>
    );
}

// ── STABLE ID / INSTANCE VALUE ──
function ChatRoom() {
    const wsRef = useRef(null);
    const messageCount = useRef(0);

    useEffect(() => {
        wsRef.current = new WebSocket("ws://localhost:3000");
        wsRef.current.onmessage = (e) => {
            messageCount.current += 1;
            console.log(`Messages received: ${messageCount.current}`);
        };
        return () => wsRef.current?.close();
    }, []);
}

// ── FORWARD REF ──
const FancyInput = React.forwardRef(({ label, ...props }, ref) => {
    return (
        <div>
            <label>{label}</label>
            <input ref={ref} {...props} />
        </div>
    );
});

// Usage
function Form() {
    const inputRef = useRef(null);
    return <FancyInput ref={inputRef} label="Name" />;
}
```

### Custom Hooks

```jsx
// ── CREATING CUSTOM HOOKS ──
function useToggle(initialValue = false) {
    const [value, setValue] = useState(initialValue);
    const toggle = useCallback(() => setValue(v => !v), []);
    const setTrue = useCallback(() => setValue(true), []);
    const setFalse = useCallback(() => setValue(false), []);
    return { value, toggle, setTrue, setFalse };
}

// Usage
function App() {
    const modal = useToggle();
    const dropdown = useToggle();

    return (
        <div>
            <button onClick={modal.toggle}>Toggle Modal</button>
            {modal.value && <Modal />}

            <button onClick={dropdown.toggle}>Toggle Dropdown</button>
            {dropdown.value && <Dropdown />}
        </div>
    );
}

// ── ASYNC DATA HOOK ──
function useAsync(asyncFn, immediate = true) {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(immediate);
    const [error, setError] = useState(null);

    const execute = useCallback(async (...args) => {
        try {
            setLoading(true);
            setError(null);
            const result = await asyncFn(...args);
            setData(result);
            return result;
        } catch (err) {
            setError(err);
            throw err;
        } finally {
            setLoading(false);
        }
    }, [asyncFn]);

    useEffect(() => {
        if (immediate) execute();
    }, [execute, immediate]);

    return { data, loading, error, execute };
}

// Usage
function UserList() {
    const { data: users, loading, error, execute: refetch } =
        useAsync(() => fetch("/api/users").then(r => r.json()));

    if (loading) return <Spinner />;
    if (error) return <div>Error: {error.message} <button onClick={refetch}>Retry</button></div>;

    return <ul>{users?.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}

// ── LOCAL STORAGE HOOK ──
function useLocalStorage(key, initialValue) {
    const [stored, setStored] = useState(() => {
        try {
            const item = localStorage.getItem(key);
            return item ? JSON.parse(item) : initialValue;
        } catch {
            return initialValue;
        }
    });

    const setValue = useCallback((value) => {
        const val = value instanceof Function ? value(stored) : value;
        setStored(val);
        localStorage.setItem(key, JSON.stringify(val));
    }, [key, stored]);

    return [stored, setValue];
}

// ── DEBOUNCE HOOK ──
function useDebounce(value, delay = 300) {
    const [debounced, setDebounced] = useState(value);

    useEffect(() => {
        const timer = setTimeout(() => setDebounced(value), delay);
        return () => clearTimeout(timer);
    }, [value, delay]);

    return debounced;
}

function SearchBar() {
    const [query, setQuery] = useState("");
    const debouncedQuery = useDebounce(query, 500);

    useEffect(() => {
        if (debouncedQuery) {
            // Fetch search results
            fetch(`/api/search?q=${debouncedQuery}`);
        }
    }, [debouncedQuery]);

    return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```

---

## Advanced Patterns

### Compound Components

```jsx
// Context untuk state sharing antar compound components
const TabsContext = React.createContext(null);

function Tabs({ children, defaultIndex = 0 }) {
    const [activeIndex, setActiveIndex] = useState(defaultIndex);

    return (
        <TabsContext.Provider value={{ activeIndex, setActiveIndex }}>
            <div className="tabs">{children}</div>
        </TabsContext.Provider>
    );
}

function TabList({ children }) {
    return <div className="tab-list">{children}</div>;
}

function Tab({ index, children }) {
    const { activeIndex, setActiveIndex } = useContext(TabsContext);
    const isActive = activeIndex === index;

    return (
        <button
            className={isActive ? "tab active" : "tab"}
            onClick={() => setActiveIndex(index)}
            role="tab"
        >
            {children}
        </button>
    );
}

function TabPanels({ children }) {
    const { activeIndex } = useContext(TabsContext);
    return <div className="tab-panels">{children[activeIndex]}</div>;
}

function TabPanel({ children }) {
    return <div className="tab-panel" role="tabpanel">{children}</div>;
}

// Attach
Tabs.TabList = TabList;
Tabs.Tab = Tab;
Tabs.TabPanels = TabPanels;
Tabs.TabPanel = TabPanel;

// Usage — clean & declarative!
function App() {
    return (
        <Tabs defaultIndex={0}>
            <Tabs.TabList>
                <Tabs.Tab index={0}>Profile</Tabs.Tab>
                <Tabs.Tab index={1}>Settings</Tabs.Tab>
                <Tabs.Tab index={2}>Billing</Tabs.Tab>
            </Tabs.TabList>
            <Tabs.TabPanels>
                <Tabs.TabPanel>Profile content...</Tabs.TabPanel>
                <Tabs.TabPanel>Settings content...</Tabs.TabPanel>
                <Tabs.TabPanel>Billing content...</Tabs.TabPanel>
            </Tabs.TabPanels>
        </Tabs>
    );
}
```

### Render Props

```jsx
// ── RENDER PROP PATTERN ──
function MouseTracker({ render }) {
    const [position, setPosition] = useState({ x: 0, y: 0 });

    useEffect(() => {
        const handler = (e) => setPosition({ x: e.clientX, y: e.clientY });
        window.addEventListener("mousemove", handler);
        return () => window.removeEventListener("mousemove", handler);
    }, []);

    return render(position);
}

// Usage
function App() {
    return (
        <MouseTracker render={({ x, y }) => (
            <p>Mouse at ({x}, {y})</p>
        )}
    );
}

// ── CHILDREN AS FUNCTION (more common) ──
function DataProvider({ url, children }) {
    const [data, setData] = useState(null);

    useEffect(() => {
        fetch(url).then(r => r.json()).then(setData);
    }, [url]);

    return children({ data });
}

// Usage
function App() {
    return (
        <DataProvider url="/api/users">
            {({ data }) => data ? <UserList users={data} /> : <Spinner />}
        </DataProvider>
    );
}
```

### Provider Pattern

```jsx
// ── MULTIPLE PROVIDERS ──
function App({ children }) {
    return (
        <AuthProvider>
            <ThemeProvider>
                <NotificationProvider>
                    <RouterProvider>
                        {children}
                    </RouterProvider>
                </NotificationProvider>
            </ThemeProvider>
        </AuthProvider>
    );
}

// ── COMPOSE PROVIDERS ──
function composeProviders(...providers) {
    return ({ children }) => providers.reduceRight(
        (child, Provider) => <Provider>{child}</Provider>,
        children
    );
}

const AppProvider = composeProviders(
    AuthProvider,
    ThemeProvider,
    NotificationProvider,
    RouterProvider
);

function App() {
    return <AppProvider><Routes /></AppProvider>;
}
```

---

## State Management

### Zustand

```jsx
import { create } from "zustand";
import { devtools, persist } from "zustand/middleware";
import { immer } from "zustand/middleware/immer";

// ── BASIC STORE ──
const useCounterStore = create((set) => ({
    count: 0,
    increment: () => set(state => ({ count: state.count + 1 })),
    decrement: () => set(state => ({ count: state.count - 1 })),
    reset: () => set({ count: 0 }),
}));

// ── WITH PERSIST ──
const useAuthStore = create(
    persist(
        (set) => ({
            user: null,
            token: null,
            login: (user, token) => set({ user, token }),
            logout: () => set({ user: null, token: null }),
        }),
        { name: "auth-storage" }
    )
);

// ── WITH IMMER (mutable-style updates) ──
const useTodoStore = create(
    devtools(
        immer((set) => ({
            todos: [],
            addTodo: (text) => set(state => {
                state.todos.push({ id: Date.now(), text, done: false });
            }),
            toggleTodo: (id) => set(state => {
                const todo = state.todos.find(t => t.id === id);
                if (todo) todo.done = !todo.done;
            }),
        }))
    )
);

// ── SELECTORS (prevent unnecessary re-renders) ──
function TodoCount() {
    // ❌ Ini bakal re-render kalau apa pun di store berubah
    // const store = useTodoStore();

    // ✅ Hanya re-render kalau todos berubah
    const count = useTodoStore(state => state.todos.length);
    return <span>{count} todos</span>;
}

// ── COMPUTED VALUES ──
const useStore = create((set, get) => ({
    todos: [],
    get completedCount() {
        return get().todos.filter(t => t.done).length;
    },
    get activeCount() {
        return get().todos.filter(t => !t.done).length;
    },
}));

// ── USAGE IN COMPONENT ──
function Counter() {
    const count = useCounterStore(state => state.count);
    const increment = useCounterStore(state => state.increment);

    return (
        <div>
            <p>{count}</p>
            <button onClick={increment}>+1</button>
        </div>
    );
}

// ── USAGE OUTSIDE COMPONENTS ──
const state = useCounterStore.getState();
console.log(state.count);
useCounterStore.setState({ count: 10 });

// ── SUBSCRIBE ──
useCounterStore.subscribe(state => {
    console.log("Count changed:", state.count);
});
```

---

## Data Fetching

### TanStack Query

```jsx
import { QueryClient, QueryClientProvider, useQuery, useMutation, useQueryClient } from "@tanstack/react-query";

// ── SETUP ──
const queryClient = new QueryClient({
    defaultOptions: {
        queries: {
            staleTime: 5 * 60 * 1000,   // 5 minutes
            gcTime: 10 * 60 * 1000,      // 10 minutes
            retry: 3,
            refetchOnWindowFocus: false,
        },
    },
});

function App() {
    return (
        <QueryClientProvider client={queryClient}>
            <AppContent />
        </QueryClientProvider>
    );
}

// ── QUERIES ──
const fetchUsers = async () => {
    const res = await fetch("/api/users");
    if (!res.ok) throw new Error("Failed to fetch users");
    return res.json();
};

const fetchUser = async (id) => {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) throw new Error("Failed to fetch user");
    return res.json();
};

function UserList() {
    const { data: users, isLoading, isError, error, refetch } = useQuery({
        queryKey: ["users"],
        queryFn: fetchUsers,
    });

    if (isLoading) return <Spinner />;
    if (isError) return <div>Error: {error.message} <button onClick={refetch}>Retry</button></div>;

    return (
        <ul>
            {users.map(user => (
                <li key={user.id}>
                    <Link to={`/users/${user.id}`}>{user.name}</Link>
                </li>
            ))}
        </ul>
    );
}

// ── DEPENDENT QUERY ──
function UserDetail({ userId }) {
    const { data: user, isLoading } = useQuery({
        queryKey: ["users", userId],
        queryFn: () => fetchUser(userId),
        enabled: !!userId,  // Hanya fetch kalau userId ada
    });
}

// ── MUTATIONS ──
function CreateUser() {
    const queryClient = useQueryClient();
    const navigate = useNavigate();

    const mutation = useMutation({
        mutationFn: async (newUser) => {
            const res = await fetch("/api/users", {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify(newUser),
            });
            if (!res.ok) throw new Error("Failed to create");
            return res.json();
        },

        // Optimistic update
        onMutate: async (newUser) => {
            await queryClient.cancelQueries({ queryKey: ["users"] });
            const previous = queryClient.getQueryData(["users"]);
            queryClient.setQueryData(["users"], old => [
                ...old, { ...newUser, id: Date.now() }
            ]);
            return { previous };
        },

        // Rollback on error
        onError: (err, newUser, context) => {
            queryClient.setQueryData(["users"], context.previous);
            toast.error("Failed to create user");
        },

        // Refetch on success
        onSuccess: () => {
            queryClient.invalidateQueries({ queryKey: ["users"] });
            toast.success("User created!");
            navigate("/users");
        },
    });

    return (
        <form onSubmit={e => {
            e.preventDefault();
            mutation.mutate({ name, email });
        }}>
            <input value={name} onChange={e => setName(e.target.value)} />
            <input value={email} onChange={e => setEmail(e.target.value)} />
            <button disabled={mutation.isPending}>
                {mutation.isPending ? "Creating..." : "Create User"}
            </button>
        </form>
    );
}

// ── INFINITE QUERY ──
function InfinitePostList() {
    const { data, fetchNextPage, hasNextPage, isFetchingNextPage } = useInfiniteQuery({
        queryKey: ["posts"],
        queryFn: ({ pageParam = 1 }) => fetchPosts(pageParam),
        getNextPageParam: (lastPage) => lastPage.nextPage,
    });

    return (
        <div>
            {data?.pages.map(page =>
                page.posts.map(post => <PostCard key={post.id} post={post} />)
            )}
            {hasNextPage && (
                <button onClick={fetchNextPage} disabled={isFetchingNextPage}>
                    {isFetchingNextPage ? "Loading..." : "Load More"}
                </button>
            )}
        </div>
    );
}
```

---

## Performance

### React.memo

```jsx
// ── MEMOIZE COMPONENT ──
const ExpensiveCard = React.memo(function Card({ title, description, onEdit }) {
    console.log("Card render:", title);
    return (
        <div className="card">
            <h3>{title}</h3>
            <p>{description}</p>
            <button onClick={() => onEdit(title)}>Edit</button>
        </div>
    );
});

// Custom comparison (default: shallow compare)
const MemoizedCard = React.memo(Card, (prev, next) => {
    return prev.title === next.title && prev.description === next.description;
});

function Parent() {
    const [count, setCount] = useState(0);

    // ❌ Setiap render, baru function dibuat
    const handleEdit = (title) => console.log(title);

    // ✅ Function stable antar render
    const stableEdit = useCallback((title) => console.log(title), []);

    return (
        <>
            <button onClick={() => setCount(c => c + 1)}>{count}</button>
            <ExpensiveCard title="Hello" description="World" onEdit={stableEdit} />
        </>
    );
}
```

### Code Splitting

```jsx
import { lazy, Suspense } from "react";

// ── ROUTE-BASED SPLITTING ──
const Dashboard = lazy(() => import("./pages/Dashboard"));
const Settings = lazy(() => import("./pages/Settings"));
const Analytics = lazy(() => import("./pages/Analytics"));

function App() {
    return (
        <Suspense fallback={<PageSpinner />}>
            <Routes>
                <Route path="/dashboard" element={<Dashboard />} />
                <Route path="/settings" element={<Settings />} />
                <Route path="/analytics" element={<Analytics />} />
            </Routes>
        </Suspense>
    );
}

// ── COMPONENT-LEVEL SPLITTING ──
const HeavyChart = lazy(() => import("./components/HeavyChart"));

function Dashboard() {
    return (
        <div>
            <h1>Dashboard</h1>
            <Suspense fallback={<ChartSkeleton />}>
                <HeavyChart />
            </Suspense>
        </div>
    );
}
```

### Profiling

```jsx
// ── React DevTools Profiler ──
// 1. Install React DevTools browser extension
// 2. Open Profiler tab
// 3. Click Record → interact with app → Stop
// 4. See which components re-rendered and why

// ── PROFILER API ──
import { Profiler } from "react";

function onRenderCallback(id, phase, actualDuration) {
    console.log({ id, phase, actualDuration });
}

function App() {
    return (
        <Profiler id="App" onRender={onRenderCallback}>
            <Header />
            <Main />
        </Profiler>
    );
}

// ── CONSOLE DEBUG ──
// Add why-did-you-render to detect unnecessary re-renders
// npm install @welldone-software/why-did-you-render
import whyDidYouRender from "@welldone-software/why-did-you-render";
whyDidYouRender(React, { trackAllPureComponents: true });
```

---

## Forms

### Controlled Components

```jsx
function LoginForm() {
    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");
    const [errors, setErrors] = useState({});

    const handleSubmit = (e) => {
        e.preventDefault();
        const errors = {};

        if (!email) errors.email = "Email required";
        else if (!/\S+@\S+\.\S+/.test(email)) errors.email = "Invalid email";

        if (!password) errors.password = "Password required";
        else if (password.length < 8) errors.password = "Min 8 characters";

        setErrors(errors);

        if (Object.keys(errors).length === 0) {
            api.login(email, password);
        }
    };

    return (
        <form onSubmit={handleSubmit}>
            <div>
                <label htmlFor="email">Email</label>
                <input
                    id="email"
                    type="email"
                    value={email}
                    onChange={e => setEmail(e.target.value)}
                    aria-invalid={!!errors.email}
                    aria-describedby={errors.email ? "email-error" : undefined}
                />
                {errors.email && <span id="email-error" role="alert">{errors.email}</span>}
            </div>

            <div>
                <label htmlFor="password">Password</label>
                <input
                    id="password"
                    type="password"
                    value={password}
                    onChange={e => setPassword(e.target.value)}
                    aria-invalid={!!errors.password}
                />
                {errors.password && <span role="alert">{errors.password}</span>}
            </div>

            <button type="submit">Login</button>
        </form>
    );
}
```

### React Hook Form

```jsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
    name: z.string().min(2, "Min 2 characters").max(50),
    email: z.string().email("Invalid email"),
    password: z.string().min(8, "Min 8 characters")
        .regex(/[A-Z]/, "Must contain uppercase")
        .regex(/[0-9]/, "Must contain number"),
    role: z.enum(["admin", "user", "guest"]),
    terms: z.literal(true, { errorMap: () => ({ message: "Must accept terms" }) }),
});

function RegisterForm() {
    const {
        register,
        handleSubmit,
        formState: { errors, isSubmitting },
        reset,
        watch,
    } = useForm({
        resolver: zodResolver(schema),
        defaultValues: { role: "user" },
    });

    const onSubmit = async (data) => {
        await api.register(data);
        reset();
        toast.success("Registered!");
    };

    return (
        <form onSubmit={handleSubmit(onSubmit)} noValidate>
            <div>
                <label htmlFor="name">Name</label>
                <input id="name" {...register("name")} />
                {errors.name && <span role="alert">{errors.name.message}</span>}
            </div>

            <div>
                <label htmlFor="email">Email</label>
                <input id="email" type="email" {...register("email")} />
                {errors.email && <span role="alert">{errors.email.message}</span>}
            </div>

            <div>
                <label htmlFor="password">Password</label>
                <input id="password" type="password" {...register("password")} />
                {errors.password && <span role="alert">{errors.password.message}</span>}
            </div>

            <div>
                <label>Role</label>
                <select {...register("role")}>
                    <option value="user">User</option>
                    <option value="admin">Admin</option>
                    <option value="guest">Guest</option>
                </select>
                {errors.role && <span role="alert">{errors.role.message}</span>}
            </div>

            <div>
                <label>
                    <input type="checkbox" {...register("terms")} />
                    I agree to terms
                </label>
                {errors.terms && <span role="alert">{errors.terms.message}</span>}
            </div>

            <button type="submit" disabled={isSubmitting}>
                {isSubmitting ? "Registering..." : "Register"}
            </button>
        </form>
    );
}
```

---

## Testing

### Vitest + React Testing Library

```jsx
// npm install -D vitest @testing-library/react @testing-library/user-event jsdom @vitejs/plugin-react

// vitest.config.js
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";

export default defineConfig({
    plugins: [react()],
    test: {
        environment: "jsdom",
        globals: true,
        setupFiles: ["./src/test/setup.js"],
    },
});
```

```js
// src/test/setup.js
import "@testing-library/jest-dom/vitest";
import { cleanup } from "@testing-library/react";
import { afterEach } from "vitest";

afterEach(() => cleanup());
```

```jsx
// src/components/Counter.jsx
export function Counter({initial = 0, step = 1}) {
    const [count, setCount] = useState(initial);
    return (
        <div>
            <span data-testid="count">{count}</span>
            <button onClick={() => setCount(c => c + step)}>Increment</button>
            <button onClick={() => setCount(c => c - step)}>Decrement</button>
        </div>
    );
}
```

```jsx
// src/components/Counter.test.jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect } from "vitest";
import { Counter } from "./Counter";

describe("Counter", () => {
    it("renders initial count", () => {
        render(<Counter initial={10} />);
        expect(screen.getByTestId("count")).toHaveTextContent("10");
    });

    it("increments count when button clicked", async () => {
        const user = userEvent.setup();
        render(<Counter />);

        await user.click(screen.getByRole("button", { name: "Increment" }));
        expect(screen.getByTestId("count")).toHaveTextContent("1");

        await user.click(screen.getByRole("button", { name: "Increment" }));
        expect(screen.getByTestId("count")).toHaveTextContent("2");
    });

    it("decrements with custom step", async () => {
        const user = userEvent.setup();
        render(<Counter initial={10} step={5} />);

        await user.click(screen.getByRole("button", { name: "Decrement" }));
        expect(screen.getByTestId("count")).toHaveTextContent("5");
    });

    it("renders within valid range", () => {
        render(<Counter initial={99} />);
        const count = screen.getByTestId("count");
        expect(Number(count.textContent)).toBeGreaterThanOrEqual(0);
    });
});
```

```jsx
// src/components/UserList.test.jsx
import { render, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect, vi } from "vitest";
import { UserList } from "./UserList";

// Mock fetch
const mockUsers = [
    { id: 1, name: "John", email: "john@example.com" },
    { id: 2, name: "Jane", email: "jane@example.com" },
];

describe("UserList", () => {
    beforeEach(() => {
        vi.spyOn(global, "fetch").mockResolvedValueOnce({
            ok: true,
            json: async () => mockUsers,
        });
    });

    afterEach(() => {
        vi.restoreAllMocks();
    });

    it("shows loading state initially", () => {
        render(<UserList />);
        expect(screen.getByText(/loading/i)).toBeInTheDocument();
    });

    it("renders users after fetch", async () => {
        render(<UserList />);

        await waitFor(() => {
            expect(screen.getByText("John")).toBeInTheDocument();
            expect(screen.getByText("Jane")).toBeInTheDocument();
        });
    });

    it("shows error on fetch failure", async () => {
        vi.spyOn(global, "fetch").mockRejectedValueOnce(new Error("Network error"));

        render(<UserList />);

        await waitFor(() => {
            expect(screen.getByText(/error/i)).toBeInTheDocument();
        });
    });

    it("filters users by search", async () => {
        const user = userEvent.setup();
        render(<UserList />);

        await waitFor(() => screen.getByText("John"));

        const search = screen.getByPlaceholderText(/search/i);
        await user.type(search, "Jane");

        expect(screen.queryByText("John")).not.toBeInTheDocument();
        expect(screen.getByText("Jane")).toBeInTheDocument();
    });
});
```

---

## React + TypeScript

```tsx
// ── TYPING PROPS ──
interface ButtonProps {
    variant?: "primary" | "secondary" | "danger";
    size?: "sm" | "md" | "lg";
    disabled?: boolean;
    loading?: boolean;
    onClick?: () => void;
    children: React.ReactNode;
}

function Button({
    variant = "primary",
    size = "md",
    disabled = false,
    loading = false,
    onClick,
    children,
}: ButtonProps) {
    return (
        <button
            className={`btn btn-${variant} btn-${size}`}
            disabled={disabled || loading}
            onClick={onClick}
        >
            {loading ? <Spinner /> : children}
        </button>
    );
}

// ── TYPING STATE ──
interface User {
    id: number;
    name: string;
    email: string;
    role: "admin" | "user" | "guest";
}

function UserProfile({ userId }: { userId: string }) {
    const [user, setUser] = useState<User | null>(null);
    const [loading, setLoading] = useState<boolean>(true);
    const [error, setError] = useState<string | null>(null);
}

// ── TYPING EVENTS ──
function Form() {
    const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
        console.log(e.target.value);
    };

    const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
        e.preventDefault();
    };

    const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
        console.log("Clicked");
    };
}

// ── GENERIC COMPONENTS ──
interface ListProps<T> {
    items: T[];
    renderItem: (item: T) => React.ReactNode;
}

function List<T extends { id: number | string }>({ items, renderItem }: ListProps<T>) {
    return (
        <ul>
            {items.map(item => (
                <li key={item.id}>{renderItem(item)}</li>
            ))}
        </ul>
    );
}

// Usage
<List<User>
    items={users}
    renderItem={user => <span>{user.name}</span>}
/>;

// ── CONTEXT WITH TYPES ──
interface AuthContextType {
    user: User | null;
    login: (user: User) => void;
    logout: () => void;
    isAuthenticated: boolean;
}

const AuthContext = createContext<AuthContextType | null>(null);

function useAuth(): AuthContextType {
    const context = useContext(AuthContext);
    if (!context) throw new Error("useAuth must be within AuthProvider");
    return context;
}
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────┐
│                  REACT BEST PRACTICES                         │
│                                                               │
│  STRUCTURE                                                    │
│  ├── Component files: PascalCase (Button.tsx)                │
│  ├── Hook files: use + camelCase (useAuth.ts)                │
│  └── Utils/helper: camelCase (formatDate.ts)                 │
│                                                               │
│  COMPONENTS                                                   │
│  ├── Small & focused (SRP)                                   │
│  ├── Composition over inheritance                            │
│  ├── Separate presentational & container components          │
│  └── Use children prop for flexibility                       │
│                                                               │
│  STATE                                                        │
│  ├── Keep state as local as possible                         │
│  ├── Lift state up hanya kalau perlu                         │
│  ├── Jangan duplicate state                                  │
│  ├── Derived state: compute, don't store                     │
│  └── Use useReducer untuk complex state                      │
│                                                               │
│  HOOKS                                                        │
│  ├── Custom hooks untuk reusable logic                       │
│  ├── use prefix untuk semua custom hooks                     │
│  ├── useEffect untuk side effects, bukan derived state       │
│  ├── Cleanup di useEffect kalau perlu                        │
│  └── Jangan pakai useRef sebagai state                       │
│                                                               │
│  PERFORMANCE                                                  │
│  ├── React.memo untuk component yang expensive               │
│  ├── useCallback untuk function yang di-pass ke child        │
│  ├── useMemo untuk computed value yang expensive             │
│  ├── Lazy load routes & heavy components                     │
│  ├── Virtualize long lists                                   │
│  └── Profile before optimize                                 │
│                                                               │
│  DATA                                                         │
│  ├── TanStack Query untuk server state                       │
│  ├── Zustand/Jotai untuk client state                        │
│  ├── Jangan pakai Redux kalau tidak perlu                    │
│  └── Optimistic updates untuk better UX                      │
│                                                               │
│  TESTING                                                      │
│  ├── Test behavior, bukan implementation                     │
│  ├── RTL: query by role, text, label (not testID)            │
│  ├── Test user flows, not component internals                │
│  └── E2E untuk critical paths                                │
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **React Docs (new):** https://react.dev
- **TanStack Query:** https://tanstack.com/query
- **Zustand:** https://zustand-demo.pmnd.rs
- **React Hook Form:** https://react-hook-form.com
- **React Testing Library:** https://testing-library.com/react
- **Epic React:** https://epicreact.dev — Kent C. Dodds (paid course)
- **React Patterns:** https://reactpatterns.com

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
