# 11. Project Structure

This document provides a detailed technical overview of DevBuddy's architecture, design patterns, and system organization.

> **Note**: For file organization and directory structure, see [10. Project Organization](Project-Organization.md).

## 🏗️ Technical Architecture

### Electron Architecture

DevBuddy follows the standard Electron architecture with clear separation between main and renderer processes:

```
┌─────────────────────────────────────────────────────────┐
│                    Main Process                         │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │   main.js       │  │  background.js  │              │
│  │                 │  │                 │              │
│  │ • Window mgmt   │  │ • Background    │              │
│  │ • App lifecycle │  │   services      │              │
│  │ • IPC setup     │  │ • Data refresh  │              │
│  │ • Menu config   │  │ • Cache mgmt    │              │
│  └─────────────────┘  └─────────────────┘              │
└─────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │    preload.js     │
                    │                   │
                    │ • Security bridge │
                    │ • API exposure    │
                    │ • Context isolation│
                    └───────────────────┘
                              │
┌─────────────────────────────────────────────────────────┐
│                  Renderer Process                       │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │   React App     │  │   Services      │              │
│  │                 │  │                 │              │
│  │ • Components    │  │ • API clients   │              │
│  │ • State mgmt    │  │ • Cache layer   │              │
│  │ • Routing       │  │ • Config mgmt   │              │
│  │ • UI rendering  │  │ • Background    │              │
│  └─────────────────┘  └─────────────────┘              │
└─────────────────────────────────────────────────────────┘
```

### React Application Architecture

The React application follows a modular, feature-based architecture:

```
┌─────────────────────────────────────────────────────────┐
│                    React App                            │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │   Contexts      │  │   Components    │              │
│  │                 │  │                 │              │
│  │ • ThemeContext  │  │ • Feature-based │              │
│  │ • Navigation    │  │   organization  │              │
│  │   Context       │  │ • Modular       │              │
│  │                 │  │   components    │              │
│  └─────────────────┘  └─────────────────┘              │
│                              │                          │
│  ┌─────────────────────────────────────────────────────┐│
│  │              Feature Components                     ││
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   ││
│  │  │  Home   │ │  Jira   │ │ GitHub  │ │ GitLab  │   ││
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘   ││
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   ││
│  │  │Redirects│ │Repos    │ │Config   │ │Layout   │   ││
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘   ││
│  └─────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────┘
```

## 🔄 Data Flow Architecture

### State Management Flow

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Services  │───▶│  Contexts   │───▶│ Components  │
│             │    │             │    │             │
│ • API calls │    │ • Global    │    │ • UI render │
│ • Cache     │    │   state     │    │ • User      │
│ • Config    │    │ • Theme     │    │   actions   │
└─────────────┘    └─────────────┘    └─────────────┘
       ▲                   │                   │
       │                   ▼                   ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Background  │    │   IPC       │    │   Events    │
│ Services    │    │   Bridge    │    │   & Actions │
└─────────────┘    └─────────────┘    └─────────────┘
```

### Component Data Flow

Each feature follows a consistent data flow pattern:

```
┌─────────────────┐
│  Main Component │
│  (Orchestrator) │
└─────────┬───────┘
          │
    ┌─────▼─────┐
    │   State   │
    │ Management│
    └─────┬─────┘
          │
    ┌─────▼─────┐
    │   API     │
    │  Calls    │
    └─────┬─────┘
          │
    ┌─────▼─────┐
    │ Sub-      │
    │ Components│
    └───────────┘
```

## 🎯 Design Patterns

### 1. **Orchestrator Pattern**
Each feature has a main orchestrator component that:
- Manages state and data flow
- Coordinates API calls
- Renders appropriate sub-components based on state
- Handles user interactions and callbacks

```jsx
// Example: GitLab.jsx (Orchestrator)
const GitLab = () => {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState(null)

  // State management and API coordination
  useEffect(() => {
    loadData()
  }, [])

  // Render appropriate component based on state
  if (loading) return <GitLabLoading />
  if (error) return <GitLabError error={error} />
  if (!data) return <GitLabEmpty />
  
  return (
    <>
      <GitLabHeader />
      <GitLabStats data={data} />
      <GitLabFilters />
      <GitLabMRList data={data} />
    </>
  )
}
```

### 2. **Component Composition Pattern**
Components are composed of smaller, focused sub-components:

```jsx
// Main component composes sub-components
<GitLab>
  <GitLabHeader />
  <GitLabStats />
  <GitLabFilters />
  <GitLabMRList>
    <GitLabMRCard />
    <GitLabMRCard />
    <GitLabMRCard />
  </GitLabMRList>
</GitLab>
```

### 3. **Service Layer Pattern**
Business logic is separated into service modules:

```javascript
// services/gitlab.js
export const gitlabService = {
  async getMergeRequests() {
    // API logic
  },
  
  async refreshCache() {
    // Cache management
  },
  
  formatData(data) {
    // Data transformation
  }
}
```

### 4. **Context Pattern**
Global state is managed through React Context:

```jsx
// contexts/ThemeContext.jsx
const ThemeContext = createContext()

export const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState('dark')
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  )
}
```

## 🔧 System Architecture

### Service Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Service Layer                        │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│  │   config.js │ │   cache.js  │ │   jira.js   │       │
│  │             │ │             │ │             │       │
│  │ • Config    │ │ • Cache     │ │ • Jira API  │       │
│  │   mgmt      │ │   system    │ │   client    │       │
│  │ • YAML      │ │ • TTL       │ │ • Status    │       │
│  │   parsing   │ │   handling  │ │   filtering │       │
│  └─────────────┘ └─────────────┘ └─────────────┘       │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│  │  github.js  │ │  gitlab.js  │ │repositories │       │
│  │             │ │             │ │    .js      │       │
│  │ • GitHub    │ │ • GitLab    │ │ • Local     │       │
│  │   API       │ │   API       │ │   repo      │       │
│  │ • PR mgmt   │ │ • MR mgmt   │ │   scanning  │       │
│  └─────────────┘ └─────────────┘ └─────────────┘       │
└─────────────────────────────────────────────────────────┘
```

### Background Service Architecture

```
┌─────────────────────────────────────────────────────────┐
│                Background Services                      │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │  Data Refresh   │  │  Cache Manager  │              │
│  │                 │  │                 │              │
│  │ • Interval-based│  │ • TTL tracking  │              │
│  │   updates       │  │ • Invalidation  │              │
│  │ • Smart timing  │  │ • Statistics    │              │
│  │ • Error handling│  │ • Background    │              │
│  └─────────────────┘  └─────────────────┘              │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │  Redirector     │  │  Config Sync    │              │
│  │   Server        │  │                 │              │
│  │                 │  │ • File watching │              │
│  │ • HTTP server   │  │ • Hot reload    │              │
│  │ • Domain mgmt   │  │ • Validation    │              │
│  │ • Path routing  │  │ • Backup        │              │
│  └─────────────────┘  └─────────────────┘              │
└─────────────────────────────────────────────────────────┘
```

## 🔄 Communication Patterns

### IPC Communication

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Main      │◄──►│  Preload    │◄──►│  Renderer   │
│  Process    │    │   Script    │    │  Process    │
│             │    │             │    │             │
│ • Window    │    │ • Security  │    │ • UI        │
│   mgmt      │    │   bridge    │    │   rendering │
│ • App       │    │ • API       │    │ • User      │
│   lifecycle │    │   exposure  │    │   input     │
│ • System    │    │ • Context   │    │ • State     │
│   services  │    │   isolation │    │   mgmt      │
└─────────────┘    └─────────────┘    └─────────────┘
```

### Event-Driven Architecture

The application uses an event-driven approach for:
- **Configuration changes** - Real-time updates across components
- **Cache invalidation** - Automatic data refresh
- **Theme switching** - Immediate UI updates
- **Navigation** - Dynamic route updates

## 🎯 Performance Architecture

### Caching Strategy

```
┌─────────────────┐
│   User Action   │
└─────────┬───────┘
          │
    ┌─────▼─────┐
    │   Cache   │
    │   Check   │
    └─────┬─────┘
          │
    ┌─────▼─────┐    ┌─────────────┐
    │ Cache Hit │    │ Cache Miss  │
    └─────┬─────┘    └─────┬───────┘
          │                │
    ┌─────▼─────┐    ┌─────▼─────┐
    │ Return    │    │ API Call  │
    │ Cached    │    │ & Cache   │
    │ Data      │    │ Update    │
    └───────────┘    └───────────┘
```

### Code Splitting

The application uses dynamic imports for:
- **Feature-based splitting** - Each major feature loads independently
- **Lazy loading** - Components load only when needed
- **Background loading** - Non-critical features load in background

## 🔒 Security Architecture

### Context Isolation

```
┌─────────────────────────────────────────────────────────┐
│                    Main Process                         │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │   Node.js API   │  │   System API    │              │
│  │   (Full Access) │  │   (Full Access) │              │
│  └─────────────────┘  └─────────────────┘              │
└─────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │    preload.js     │
                    │                   │
                    │ • Limited API     │
                    │ • Security        │
                    │ • Validation      │
                    └───────────────────┘
                              │
┌─────────────────────────────────────────────────────────┐
│                  Renderer Process                       │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │   React App     │  │   DOM API       │              │
│  │   (Sandboxed)   │  │   (Sandboxed)   │              │
│  └─────────────────┘  └─────────────────┘              │
└─────────────────────────────────────────────────────────┘
```

### API Security

- **Input validation** - All user inputs are validated
- **Output sanitization** - Data is sanitized before rendering
- **CORS handling** - Proper cross-origin request handling
- **Error boundaries** - Graceful error handling without data leakage

## 📊 Architecture Metrics

### Component Complexity

| Metric | Before Refactoring | After Refactoring | Improvement |
|--------|-------------------|-------------------|-------------|
| **Lines per Component** | 565-1070 | 145-435 | **48-75%** |
| **Cyclomatic Complexity** | High | Low | **Significant** |
| **Coupling** | Tight | Loose | **High** |
| **Cohesion** | Low | High | **High** |
| **Testability** | Difficult | Easy | **High** |

### Performance Metrics

- **Initial Load Time**: Optimized through code splitting
- **Memory Usage**: Reduced through component isolation
- **Bundle Size**: Minimized through tree shaking
- **Cache Hit Rate**: Improved through intelligent caching

This technical architecture provides a solid foundation for scalability, maintainability, and performance while ensuring security and user experience quality.
