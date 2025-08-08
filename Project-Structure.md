# 11. Project Structure

DevBuddy follows a well-organized project structure that separates concerns and promotes maintainability. This document provides a detailed technical overview of the project architecture and component breakdown.

> **Note**: For a comprehensive overview of file organization, see [10. Project Organization](Project-Organization.md).

## Root Directory Structure

```
devbuddy/
├── src/                           # Source code
├── scripts/                       # Build and utility scripts
├── assets/                        # App assets and icons
├── dist-renderer/                 # Built React app (generated)
├── venv/                          # Python virtual environment (generated)
├── package.json                   # Project configuration
├── package-lock.json              # Dependency lock file
├── vite.config.js                 # Vite configuration
├── tailwind.config.js             # Tailwind CSS configuration
├── postcss.config.cjs             # PostCSS configuration
├── eslint.config.js               # ESLint configuration
├── commitlint.config.js           # Commit message linting
├── CHANGELOG.md                   # Version history
└── README.md                      # Project overview
```

## Source Code Structure (`src/`)

### Main Process Files

```
src/
├── main.js                        # Main Electron process
├── preload.js                     # Preload script for secure IPC
├── background.js                  # Background tasks and services
├── index.html                     # HTML template
└── assets/                        # App assets
```

#### `main.js`
- **Purpose**: Main Electron process entry point
- **Responsibilities**:
  - Create and manage application windows
  - Handle application lifecycle events
  - Set up IPC communication with renderer process
  - Configure application menu and shortcuts
  - Handle background refresh functionality

#### `preload.js`
- **Purpose**: Secure bridge between main and renderer processes
- **Responsibilities**:
  - Expose safe APIs to renderer process
  - Handle IPC communication security
  - Provide context isolation
  - Define electronAPI interface

#### `background.js`
- **Purpose**: Background service management
- **Responsibilities**:
  - Manage background refresh intervals
  - Handle service lifecycle
  - Coordinate data updates
  - Manage cache invalidation

### Renderer Process (`src/renderer/`)

```
src/renderer/
├── main.jsx                       # React entry point
├── App.jsx                        # Main App component
├── index.css                      # Tailwind CSS imports
├── contexts/                      # React contexts
├── components/                    # React components (organized by feature)
└── services/                      # API services with caching
```

#### `main.jsx`
- **Purpose**: React application entry point
- **Responsibilities**:
  - Initialize React application
  - Set up providers and contexts
  - Configure routing
  - Handle theme initialization

#### `App.jsx`
- **Purpose**: Main application component
- **Responsibilities**:
  - Application routing and navigation
  - Theme management
  - Layout structure
  - Context providers

#### `index.css`
- **Purpose**: Global styles and Tailwind CSS imports
- **Contents**:
  - Tailwind CSS directives
  - Custom CSS variables
  - Global styles
  - Theme definitions

### Contexts (`src/renderer/contexts/`)

```
src/renderer/contexts/
├── ThemeContext.jsx               # Theme management
└── NavigationContext.jsx          # Navigation state management
```

#### `ThemeContext.jsx`
- **Purpose**: Global theme state management
- **Features**:
  - Dark/light theme switching
  - Theme persistence
  - CSS variable management
  - Theme-aware component updates

#### `NavigationContext.jsx`
- **Purpose**: Navigation state and routing
- **Features**:
  - Current route tracking
  - Navigation history
  - Route protection
  - Dynamic navigation updates

### Components (`src/renderer/components/`)

Components are organized by feature, with each feature having its own directory containing the main component and related sub-components.

```
src/renderer/components/
├── home/                          # Home page components (refactored)
├── layout/                        # Layout components
├── configuration/                 # Configuration pages
├── jira/                          # Jira page components (refactored)
├── github/                        # GitHub page components (refactored)
├── gitlab/                        # GitLab page components (refactored)
├── redirects/                     # Redirects components (refactored)
├── repositories/                  # Repository management (refactored)
├── bookmarks/                     # Bookmarks components
└── common/                        # Shared components
```

#### Home Components (`home/`)

```
home/
├── Home.jsx                       # Main orchestrator component (375 lines)
├── HomeHeader.jsx                 # Header with time and refresh controls
├── HomeStats.jsx                  # Statistics cards
├── HomeIntegrationStatus.jsx      # Integration status overview
├── HomeBookmarks.jsx              # Bookmarks section
├── HomeRecentActivity.jsx         # Recent activity feed
├── HomeQuickActions.jsx           # Quick action buttons
├── HomeLoading.jsx                # Loading state
├── HomeError.jsx                  # Error state
├── HomeUtils.jsx                  # Utility functions
├── index.js                       # Centralized exports
└── README.md                      # Component documentation
```

#### Layout Components (`layout/`)

```
layout/
├── Sidebar.jsx                    # Dynamic navigation with integration status
├── ThemeToggle.jsx                # Theme switching component
├── Toast.jsx                      # Toast notification system
└── ProtectedRoute.jsx             # Route protection for disabled integrations
```

#### Configuration Components (`configuration/`)

```
configuration/
├── Configuration.jsx              # Main configuration with import/export
├── ConfigurationActions.jsx       # Configuration action buttons
├── ConfigurationUtils.js          # Configuration utilities
├── GitHubConfig.jsx               # GitHub integration configuration
├── GitLabConfig.jsx               # GitLab integration configuration
├── JiraConfig.jsx                 # Jira integration configuration
├── JiraStatusConfig.jsx           # Jira status filtering configuration
├── RepositoriesConfig.jsx         # Repository management configuration
├── AppSettings.jsx                # Application settings
└── ImportExportInfo.jsx           # Import/export information display
```

#### Jira Components (`jira/`)

```
jira/
├── Jira.jsx                       # Main orchestrator component (149 lines)
├── JiraHeader.jsx                 # Header with title and description
├── JiraStats.jsx                  # Statistics cards
├── JiraFilters.jsx                # Search and filter controls
├── JiraIssueCard.jsx              # Individual issue card
├── JiraLoading.jsx                # Loading state
├── JiraError.jsx                  # Error state
├── JiraEmpty.jsx                  # Empty state
├── JiraUtils.jsx                  # Utility functions
├── index.js                       # Centralized exports
└── README.md                      # Component documentation
```

#### GitHub Components (`github/`)

```
github/
├── GitHub.jsx                     # Main orchestrator component (145 lines)
├── GitHubHeader.jsx               # Header with title and description
├── GitHubStats.jsx                # Statistics cards
├── GitHubFilters.jsx              # Search and filter controls
├── GitHubPRCard.jsx               # Individual PR card
├── GitHubLoading.jsx              # Loading state
├── GitHubError.jsx                # Error state
├── GitHubEmpty.jsx                # Empty state
├── GitHubUtils.js                 # Utility functions
├── index.js                       # Centralized exports
└── README.md                      # Component documentation
```

#### GitLab Components (`gitlab/`)

```
gitlab/
├── GitLab.jsx                     # Main orchestrator component (145 lines)
├── GitLabHeader.jsx               # Header with title and description
├── GitLabStats.jsx                # Statistics cards
├── GitLabFilters.jsx              # Search and filter controls
├── GitLabMRCard.jsx               # Individual MR card
├── GitLabLoading.jsx              # Loading state
├── GitLabError.jsx                # Error state
├── GitLabEmpty.jsx                # Empty state
├── GitLabUtils.js                 # Utility functions
├── index.js                       # Centralized exports
└── README.md                      # Component documentation
```

#### Redirects Components (`redirects/`)

```
redirects/
├── Redirects.jsx                  # Main orchestrator component (435 lines)
├── RedirectsHeader.jsx            # Header with title and description
├── RedirectsMessage.jsx           # Success/error message display
├── RedirectsServerStatus.jsx      # Server status and controls
├── RedirectsDomainCard.jsx        # Domain card with redirects
├── RedirectsPathRow.jsx           # Individual redirect path row
├── RedirectsEmpty.jsx             # Empty state
├── RedirectsLoading.jsx           # Loading state
├── RedirectsUtils.jsx             # Utility functions
├── index.js                       # Centralized exports
└── README.md                      # Component documentation
```

#### Repositories Components (`repositories/`)

```
repositories/
├── Repositories.jsx               # Main orchestrator component (354 lines)
├── RepositoriesHeader.jsx         # Header with title and controls
├── RepositoriesDirectories.jsx    # List of configured directories
├── RepositoriesSearch.jsx         # Search bar with keyboard shortcuts
├── RepositoriesFolders.jsx        # Grid of repository folders
├── RepositoriesDetails.jsx        # Detailed repository information
├── RepositoriesLoading.jsx        # Loading state
├── RepositoriesError.jsx          # Error state
├── RepositoriesDisabled.jsx       # Disabled state
├── GitGraph.jsx                   # Git commit history visualization
├── RepositoriesUtils.jsx          # Utility functions
├── index.js                       # Centralized exports
└── README.md                      # Component documentation
```

#### Bookmarks Components (`bookmarks/`)

```
bookmarks/
├── Bookmarks.jsx                  # Main bookmarks component
├── BookmarkCard.jsx               # Individual bookmark card
├── BookmarkModal.jsx              # Add/edit bookmark modal
├── BookmarkSearch.jsx             # Bookmark search functionality
├── BookmarkUtils.js               # Bookmark utilities
├── CategoryCard.jsx               # Category display component
└── CategoryModal.jsx              # Category management modal
```

#### Common Components (`common/`)

```
common/
└── IconSelector.jsx               # Icon selection component
```

### Services (`src/renderer/services/`)

```
src/renderer/services/
├── config.js                      # Configuration management
├── cache.js                       # Cache service with TTL
├── jira.js                        # Jira service with status filtering
├── github.js                      # GitHub service
├── gitlab.js                      # GitLab service
├── repositories.js                # Local repository management
└── redirector.js                  # Local redirect service
```

#### `config.js`
- **Purpose**: Configuration management and persistence
- **Features**:
  - YAML configuration file handling
  - Configuration validation
  - Default configuration management
  - Configuration import/export

#### `cache.js`
- **Purpose**: Intelligent caching system
- **Features**:
  - TTL-based cache management
  - Cache invalidation strategies
  - Background cache warming
  - Cache statistics and monitoring

#### `jira.js`
- **Purpose**: Jira API integration
- **Features**:
  - Issue fetching and filtering
  - Status-based filtering
  - User information retrieval
  - Issue details and comments

#### `github.js`
- **Purpose**: GitHub API integration
- **Features**:
  - Pull request management
  - Repository information
  - User and organization data
  - Review and comment handling

#### `gitlab.js`
- **Purpose**: GitLab API integration
- **Features**:
  - Merge request management
  - Project information
  - User data retrieval
  - MR details and comments

#### `repositories.js`
- **Purpose**: Local repository management
- **Features**:
  - Directory scanning
  - Git repository detection
  - Repository information extraction
  - Editor integration

#### `redirector.js`
- **Purpose**: Local redirect service
- **Features**:
  - HTTP redirect server
  - Domain and path management
  - Server status monitoring
  - Configuration validation

### Assets (`src/assets/`)

```
src/assets/
├── devbuddy_1024x1024_for_icns.png # Source icon for generation
├── devbuddy.icns                    # macOS app icon
├── devbuddy.ico                     # Windows app icon
├── icon.png                         # Generic app icon
├── icon.svg                         # Vector app icon
├── icon@1x.png                      # 1x resolution icon
├── icon@2x.png                      # 2x resolution icon
├── icon@3x.png                      # 3x resolution icon
├── icon@4x.png                      # 4x resolution icon
├── devbuddy.iconset/                # macOS icon set
├── linux/                           # Linux icons
├── macos/                           # macOS icons
└── windows/                         # Windows icons
```

## Scripts (`scripts/`)

```
scripts/
├── generate-icons-python.py        # Icon generation for all platforms
└── requirements.txt                # Python dependencies for icon generation
```

### `generate-icons-python.py`
- **Purpose**: Generate app icons for all platforms
- **Features**:
  - macOS `.icns` file generation
  - Windows `.ico` file generation
  - Linux PNG icon generation
  - Multiple resolution support
  - Cross-platform compatibility

## Configuration Files

### `package.json`
- **Purpose**: Project configuration and dependencies
- **Contents**:
  - Project metadata
  - Dependencies and devDependencies
  - Scripts and build commands
  - Electron configuration
  - Build targets

### `vite.config.js`
- **Purpose**: Vite build tool configuration
- **Features**:
  - React plugin configuration
  - Build optimization
  - Development server settings
  - Asset handling

### `tailwind.config.js`
- **Purpose**: Tailwind CSS configuration
- **Features**:
  - Custom color schemes
  - Dark mode configuration
  - Custom utilities
  - Responsive breakpoints

### `eslint.config.js`
- **Purpose**: Code linting configuration
- **Features**:
  - React-specific rules
  - JavaScript/JSX linting
  - Code style enforcement
  - Error prevention

### `commitlint.config.js`
- **Purpose**: Commit message linting
- **Features**:
  - Conventional commit format
  - Commit type validation
  - Message length limits
  - Automated enforcement

## Build Output

### `dist-renderer/`
- **Purpose**: Built React application
- **Contents**:
  - Optimized JavaScript bundles
  - CSS files
  - Static assets
  - HTML template

### `venv/`
- **Purpose**: Python virtual environment
- **Contents**:
  - Python dependencies for icon generation
  - Isolated Python environment
  - Script execution environment

## Key Design Principles

### 1. **Separation of Concerns**
- Clear separation between main and renderer processes
- Feature-based component organization
- Service layer for API interactions

### 2. **Modularity**
- Each feature has its own directory
- Reusable components and utilities
- Centralized exports for clean imports

### 3. **Scalability**
- Consistent patterns across components
- Extensible service architecture
- Clear configuration management

### 4. **Maintainability**
- Well-documented structure
- Consistent naming conventions
- Clear file organization

### 5. **Performance**
- Optimized build configuration
- Efficient caching strategies
- Background processing capabilities

## Development Workflow

### Adding New Features

1. **Create feature directory** in `src/renderer/components/`
2. **Add main component** with orchestrator pattern
3. **Create sub-components** following established patterns
4. **Add utility functions** in separate utils file
5. **Create service** in `src/renderer/services/` if needed
6. **Add to index.js** for centralized exports
7. **Update documentation** with README.md

### Component Guidelines

1. **Follow naming conventions** (PascalCase for components)
2. **Use consistent file structure** (main component + sub-components + utils)
3. **Implement error boundaries** for robust error handling
4. **Add loading and error states** for better UX
5. **Use utility functions** for data manipulation
6. **Document component purpose** in README files

### Service Guidelines

1. **Single responsibility** for each service
2. **Consistent API patterns** across services
3. **Error handling** and retry mechanisms
4. **Caching strategies** for performance
5. **Configuration validation** for reliability

This structure provides a solid foundation for continued development and maintenance of the DevBuddy application.
