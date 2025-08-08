# API Reference

## 🔌 Overview

This document provides comprehensive API reference for DevBuddy's internal APIs, external integrations, and development interfaces.

## 🏗️ Architecture APIs

### Electron IPC APIs

**Main Process APIs**
```javascript
// Available in renderer process via window.electronAPI
window.electronAPI = {
  // Configuration management
  getConfig: () => Promise<Object>,
  setConfig: (config: Object) => Promise<void>,
  resetConfig: () => Promise<void>,
  
  // Integration APIs
  jira: {
    getIssues: (params: Object) => Promise<Array>,
    getProjects: () => Promise<Array>,
    testConnection: (credentials: Object) => Promise<boolean>
  },
  
  github: {
    getPullRequests: (params: Object) => Promise<Array>,
    getRepositories: () => Promise<Array>,
    testConnection: (token: string) => Promise<boolean>
  },
  
  gitlab: {
    getMergeRequests: (params: Object) => Promise<Array>,
    getProjects: () => Promise<Array>,
    testConnection: (credentials: Object) => Promise<boolean>
  },
  
  // Local services
  redirector: {
    startServer: () => Promise<boolean>,
    stopServer: () => Promise<boolean>,
    getStatus: () => Promise<Object>,
    addRedirect: (redirect: Object) => Promise<void>
  },
  
  repositories: {
    scanDirectories: (paths: Array) => Promise<Array>,
    getRepositories: () => Promise<Array>,
    openRepository: (path: string) => Promise<void>
  },
  
  bookmarks: {
    getBookmarks: () => Promise<Array>,
    addBookmark: (bookmark: Object) => Promise<void>,
    updateBookmark: (id: string, bookmark: Object) => Promise<void>,
    deleteBookmark: (id: string) => Promise<void>
  }
};
```

### Service APIs

**Configuration Service**
```javascript
// services/config.js
export const configService = {
  /**
   * Load configuration from file
   * @returns {Promise<Object>} Configuration object
   */
  load: async () => Promise<Object>,
  
  /**
   * Save configuration to file
   * @param {Object} config - Configuration object
   * @returns {Promise<void>}
   */
  save: async (config: Object) => Promise<void>,
  
  /**
   * Get configuration value
   * @param {string} key - Configuration key
   * @param {*} defaultValue - Default value
   * @returns {*} Configuration value
   */
  get: (key: string, defaultValue?: any) => any,
  
  /**
   * Set configuration value
   * @param {string} key - Configuration key
   * @param {*} value - Configuration value
   * @returns {Promise<void>}
   */
  set: async (key: string, value: any) => Promise<void>,
  
  /**
   * Reset configuration to defaults
   * @returns {Promise<void>}
   */
  reset: async () => Promise<void>
};
```

**Cache Service**
```javascript
// services/cache.js
export const cacheService = {
  /**
   * Get cached data
   * @param {string} key - Cache key
   * @returns {*} Cached data or null
   */
  get: (key: string) => any,
  
  /**
   * Set cached data
   * @param {string} key - Cache key
   * @param {*} data - Data to cache
   * @param {number} ttl - Time to live in seconds
   * @returns {void}
   */
  set: (key: string, data: any, ttl?: number) => void,
  
  /**
   * Delete cached data
   * @param {string} key - Cache key
   * @returns {boolean} Success status
   */
  delete: (key: string) => boolean,
  
  /**
   * Clear all cached data
   * @returns {void}
   */
  clear: () => void,
  
  /**
   * Get cache statistics
   * @returns {Object} Cache statistics
   */
  getStats: () => Object
};
```

## 🔌 Integration APIs

### Jira API

**Jira Service**
```javascript
// services/jira.js
export const jiraService = {
  /**
   * Authenticate with Jira
   * @param {Object} credentials - Authentication credentials
   * @returns {Promise<boolean>} Authentication success
   */
  authenticate: async (credentials: {
    url: string,
    username: string,
    apiToken: string
  }) => Promise<boolean>,
  
  /**
   * Get Jira issues
   * @param {Object} params - Query parameters
   * @returns {Promise<Array>} Array of issues
   */
  getIssues: async (params: {
    jql?: string,
    maxResults?: number,
    fields?: Array<string>,
    expand?: string
  }) => Promise<Array>,
  
  /**
   * Get Jira projects
   * @returns {Promise<Array>} Array of projects
   */
  getProjects: async () => Promise<Array>,
  
  /**
   * Get issue by ID
   * @param {string} issueId - Issue ID
   * @returns {Promise<Object>} Issue object
   */
  getIssue: async (issueId: string) => Promise<Object>,
  
  /**
   * Update issue
   * @param {string} issueId - Issue ID
   * @param {Object} updates - Issue updates
   * @returns {Promise<Object>} Updated issue
   */
  updateIssue: async (issueId: string, updates: Object) => Promise<Object>,
  
  /**
   * Test connection
   * @returns {Promise<boolean>} Connection status
   */
  testConnection: async () => Promise<boolean>
};
```

### GitHub API

**GitHub Service**
```javascript
// services/github.js
export const githubService = {
  /**
   * Authenticate with GitHub
   * @param {string} token - Personal access token
   * @returns {Promise<boolean>} Authentication success
   */
  authenticate: async (token: string) => Promise<boolean>,
  
  /**
   * Get pull requests
   * @param {Object} params - Query parameters
   * @returns {Promise<Array>} Array of pull requests
   */
  getPullRequests: async (params: {
    owner?: string,
    repo?: string,
    state?: 'open' | 'closed' | 'all',
    per_page?: number
  }) => Promise<Array>,
  
  /**
   * Get repositories
   * @param {Object} params - Query parameters
   * @returns {Promise<Array>} Array of repositories
   */
  getRepositories: async (params: {
    type?: 'all' | 'owner' | 'member',
    sort?: 'created' | 'updated' | 'pushed' | 'full_name',
    per_page?: number
  }) => Promise<Array>,
  
  /**
   * Get repository
   * @param {string} owner - Repository owner
   * @param {string} repo - Repository name
   * @returns {Promise<Object>} Repository object
   */
  getRepository: async (owner: string, repo: string) => Promise<Object>,
  
  /**
   * Get user information
   * @returns {Promise<Object>} User object
   */
  getUser: async () => Promise<Object>,
  
  /**
   * Test connection
   * @returns {Promise<boolean>} Connection status
   */
  testConnection: async () => Promise<boolean>
};
```

### GitLab API

**GitLab Service**
```javascript
// services/gitlab.js
export const gitlabService = {
  /**
   * Authenticate with GitLab
   * @param {Object} credentials - Authentication credentials
   * @returns {Promise<boolean>} Authentication success
   */
  authenticate: async (credentials: {
    url: string,
    token: string
  }) => Promise<boolean>,
  
  /**
   * Get merge requests
   * @param {Object} params - Query parameters
   * @returns {Promise<Array>} Array of merge requests
   */
  getMergeRequests: async (params: {
    project_id?: number,
    state?: 'opened' | 'closed' | 'merged' | 'all',
    per_page?: number
  }) => Promise<Array>,
  
  /**
   * Get projects
   * @param {Object} params - Query parameters
   * @returns {Promise<Array>} Array of projects
   */
  getProjects: async (params: {
    membership?: boolean,
    order_by?: string,
    per_page?: number
  }) => Promise<Array>,
  
  /**
   * Get project
   * @param {number} projectId - Project ID
   * @returns {Promise<Object>} Project object
   */
  getProject: async (projectId: number) => Promise<Object>,
  
  /**
   * Get user information
   * @returns {Promise<Object>} User object
   */
  getUser: async () => Promise<Object>,
  
  /**
   * Test connection
   * @returns {Promise<boolean>} Connection status
   */
  testConnection: async () => Promise<boolean>
};
```

## 🏠 Local Service APIs

### Redirector Service

**Redirector API**
```javascript
// services/redirector.js
export const redirectorService = {
  /**
   * Start redirector server
   * @param {Object} config - Server configuration
   * @returns {Promise<boolean>} Server start status
   */
  startServer: async (config: {
    port?: number,
    host?: string
  }) => Promise<boolean>,
  
  /**
   * Stop redirector server
   * @returns {Promise<boolean>} Server stop status
   */
  stopServer: async () => Promise<boolean>,
  
  /**
   * Get server status
   * @returns {Promise<Object>} Server status
   */
  getStatus: async () => Promise<{
    running: boolean,
    port: number,
    host: string,
    redirects: Array<Object>
  }>,
  
  /**
   * Add redirect rule
   * @param {Object} redirect - Redirect configuration
   * @returns {Promise<void>}
   */
  addRedirect: async (redirect: {
    domain: string,
    path: string,
    target: string,
    description?: string
  }) => Promise<void>,
  
  /**
   * Remove redirect rule
   * @param {string} domain - Domain name
   * @param {string} path - Path pattern
   * @returns {Promise<void>}
   */
  removeRedirect: async (domain: string, path: string) => Promise<void>,
  
  /**
   * Get all redirects
   * @returns {Promise<Array>} Array of redirects
   */
  getRedirects: async () => Promise<Array>
};
```

### Repository Service

**Repository API**
```javascript
// services/repositories.js
export const repositoryService = {
  /**
   * Scan directories for repositories
   * @param {Array<string>} paths - Directory paths
   * @returns {Promise<Array>} Array of repositories
   */
  scanDirectories: async (paths: Array<string>) => Promise<Array>,
  
  /**
   * Get all repositories
   * @returns {Promise<Array>} Array of repositories
   */
  getRepositories: async () => Promise<Array>,
  
  /**
   * Get repository information
   * @param {string} path - Repository path
   * @returns {Promise<Object>} Repository information
   */
  getRepositoryInfo: async (path: string) => Promise<Object>,
  
  /**
   * Open repository in file explorer
   * @param {string} path - Repository path
   * @returns {Promise<void>}
   */
  openRepository: async (path: string) => Promise<void>,
  
  /**
   * Open repository in terminal
   * @param {string} path - Repository path
   * @returns {Promise<void>}
   */
  openInTerminal: async (path: string) => Promise<void>,
  
  /**
   * Get repository commits
   * @param {string} path - Repository path
   * @param {number} limit - Number of commits
   * @returns {Promise<Array>} Array of commits
   */
  getCommits: async (path: string, limit?: number) => Promise<Array>
};
```

## 📚 Data Models

### Issue Model

**Jira Issue**
```typescript
interface JiraIssue {
  id: string;
  key: string;
  summary: string;
  description?: string;
  status: {
    id: string;
    name: string;
    category: string;
  };
  priority: {
    id: string;
    name: string;
    iconUrl: string;
  };
  assignee?: {
    displayName: string;
    emailAddress: string;
    avatarUrl: string;
  };
  reporter: {
    displayName: string;
    emailAddress: string;
    avatarUrl: string;
  };
  project: {
    id: string;
    key: string;
    name: string;
  };
  created: string;
  updated: string;
  dueDate?: string;
  labels: Array<string>;
  components: Array<{
    id: string;
    name: string;
  }>;
}
```

### Pull Request Model

**GitHub Pull Request**
```typescript
interface GitHubPullRequest {
  id: number;
  number: number;
  title: string;
  body?: string;
  state: 'open' | 'closed';
  merged: boolean;
  mergeable: boolean;
  mergeableState: string;
  user: {
    login: string;
    avatarUrl: string;
  };
  assignees: Array<{
    login: string;
    avatarUrl: string;
  }>;
  requestedReviewers: Array<{
    login: string;
    avatarUrl: string;
  }>;
  repository: {
    name: string;
    fullName: string;
    owner: {
      login: string;
    };
  };
  head: {
    ref: string;
    sha: string;
  };
  base: {
    ref: string;
    sha: string;
  };
  createdAt: string;
  updatedAt: string;
  closedAt?: string;
  mergedAt?: string;
  comments: number;
  reviewComments: number;
  commits: number;
  additions: number;
  deletions: number;
  changedFiles: number;
}
```

### Merge Request Model

**GitLab Merge Request**
```typescript
interface GitLabMergeRequest {
  id: number;
  iid: number;
  title: string;
  description?: string;
  state: 'opened' | 'closed' | 'merged';
  mergeStatus: string;
  mergeable: boolean;
  mergeableDiscussionsState: string;
  author: {
    id: number;
    name: string;
    username: string;
    avatarUrl: string;
  };
  assignees: Array<{
    id: number;
    name: string;
    username: string;
    avatarUrl: string;
  }>;
  reviewers: Array<{
    id: number;
    name: string;
    username: string;
    avatarUrl: string;
  }>;
  project: {
    id: number;
    name: string;
    path: string;
    fullPath: string;
  };
  sourceBranch: string;
  targetBranch: string;
  sourceProjectId: number;
  targetProjectId: number;
  createdAt: string;
  updatedAt: string;
  closedAt?: string;
  mergedAt?: string;
  userNotesCount: number;
  upvotes: number;
  downvotes: number;
  changesCount: string;
  webUrl: string;
}
```

## 🔧 Utility APIs

### Date Utilities

**Date Formatting**
```javascript
// utils/dateUtils.js
export const dateUtils = {
  /**
   * Format date for display
   * @param {Date|string} date - Date to format
   * @param {string} format - Format string
   * @returns {string} Formatted date
   */
  format: (date: Date | string, format?: string) => string,
  
  /**
   * Get relative time (e.g., "2 hours ago")
   * @param {Date|string} date - Date to format
   * @returns {string} Relative time string
   */
  getRelativeTime: (date: Date | string) => string,
  
  /**
   * Check if date is today
   * @param {Date|string} date - Date to check
   * @returns {boolean} True if date is today
   */
  isToday: (date: Date | string) => boolean,
  
  /**
   * Check if date is this week
   * @param {Date|string} date - Date to check
   * @returns {boolean} True if date is this week
   */
  isThisWeek: (date: Date | string) => boolean
};
```

### String Utilities

**String Formatting**
```javascript
// utils/stringUtils.js
export const stringUtils = {
  /**
   * Truncate string to specified length
   * @param {string} str - String to truncate
   * @param {number} length - Maximum length
   * @param {string} suffix - Suffix to add
   * @returns {string} Truncated string
   */
  truncate: (str: string, length: number, suffix?: string) => string,
  
  /**
   * Capitalize first letter
   * @param {string} str - String to capitalize
   * @returns {string} Capitalized string
   */
  capitalize: (str: string) => string,
  
  /**
   * Convert to title case
   * @param {string} str - String to convert
   * @returns {string} Title case string
   */
  titleCase: (str: string) => string,
  
  /**
   * Generate slug from string
   * @param {string} str - String to slugify
   * @returns {string} Slug string
   */
  slugify: (str: string) => string
};
```

## 🐛 Error Handling

### Error Types

**API Errors**
```javascript
class APIError extends Error {
  constructor(message: string, status: number, code?: string) {
    super(message);
    this.name = 'APIError';
    this.status = status;
    this.code = code;
  }
}

class AuthenticationError extends APIError {
  constructor(message: string) {
    super(message, 401, 'AUTHENTICATION_FAILED');
    this.name = 'AuthenticationError';
  }
}

class RateLimitError extends APIError {
  constructor(message: string, retryAfter?: number) {
    super(message, 429, 'RATE_LIMIT_EXCEEDED');
    this.name = 'RateLimitError';
    this.retryAfter = retryAfter;
  }
}
```

### Error Handling Patterns

**Service Error Handling**
```javascript
// Error handling in services
const handleAPIError = (error) => {
  if (error.status === 401) {
    throw new AuthenticationError('Invalid credentials');
  }
  
  if (error.status === 429) {
    throw new RateLimitError('Rate limit exceeded', error.retryAfter);
  }
  
  throw new APIError(error.message, error.status);
};

// Usage in service methods
const getData = async () => {
  try {
    const response = await fetch('/api/data');
    if (!response.ok) {
      throw new APIError('Failed to fetch data', response.status);
    }
    return await response.json();
  } catch (error) {
    handleAPIError(error);
  }
};
```

## 📊 Response Formats

### Standard Response

**Success Response**
```javascript
{
  success: true,
  data: any,
  message?: string,
  timestamp: string
}
```

**Error Response**
```javascript
{
  success: false,
  error: {
    code: string,
    message: string,
    details?: any
  },
  timestamp: string
}
```

### Paginated Response

**Paginated Data**
```javascript
{
  success: true,
  data: Array<any>,
  pagination: {
    page: number,
    perPage: number,
    total: number,
    totalPages: number,
    hasNext: boolean,
    hasPrev: boolean
  },
  timestamp: string
}
```

---

**Next**: [Component Architecture](development/Component-Architecture) | [Development Guide](development/Development-Guide)
