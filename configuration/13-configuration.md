# Configuration Guide

## ⚙️ Overview

DevBuddy's configuration system allows you to customize all aspects of the application, from integrations to appearance and behavior. This guide covers all configuration options and best practices.

## 📁 Configuration Files

### Main Configuration
- **Location**: `~/.devbuddy/config.yaml`
- **Format**: YAML
- **Permissions**: User read/write

### Example Configuration

```yaml
# DevBuddy Configuration
app:
  name: "DevBuddy"
  version: "1.0.0"
  theme: "dark"  # dark, light, auto
  language: "en"  # en, pt, es, fr

# Integrations
integrations:
  jira:
    enabled: true
    url: "https://your-company.atlassian.net"
    username: "your-email@company.com"
    apiToken: "your-api-token"
    
  github:
    enabled: true
    token: "your-github-token"
    username: "your-github-username"
    
  gitlab:
    enabled: true
    url: "https://gitlab.com"
    token: "your-gitlab-token"
    username: "your-gitlab-username"

# Local Services
services:
  redirector:
    enabled: true
    port: 80
    autoStart: true
    
  repositories:
    enabled: true
    scanInterval: 300  # seconds
    directories:
      - path: "/Users/username/Projects"
        name: "Personal Projects"
        enabled: true

# Bookmarks
bookmarks:
  enabled: true
  categories:
    - name: "Development"
      icon: "code"
      color: "#3B82F6"
    - name: "Production"
      icon: "server"
      color: "#EF4444"

# Cache Settings
cache:
  enabled: true
  ttl: 300  # seconds
  maxSize: 100  # MB
  cleanupInterval: 3600  # seconds
```

## 🔧 Integration Configuration

### Jira Configuration

```yaml
jira:
  enabled: true
  url: "https://your-company.atlassian.net"
  username: "your-email@company.com"
  apiToken: "your-api-token"
  
  # Custom status filters
  statusFilters:
    - name: "My Tasks"
      jql: "assignee = currentUser() AND status != Done"
    - name: "In Progress"
      jql: "status IN ('In Progress', 'Review')"
    - name: "Blocked"
      jql: "status = 'Blocked' OR status = 'Waiting'"
      
  # Project settings
  projects:
    - key: "PROJ"
      name: "My Project"
      enabled: true
```

### GitHub Configuration

```yaml
github:
  enabled: true
  token: "your-personal-access-token"
  username: "your-github-username"
  
  # Repository filters
  repositories:
    - "your-username/project-name"
    - "organization/repo-name"
    
  # PR filters
  pullRequestFilters:
    - name: "My PRs"
      query: "author:@me is:pr is:open"
    - name: "Review Requests"
      query: "review-requested:@me is:pr is:open"
```

### GitLab Configuration

```yaml
gitlab:
  enabled: true
  url: "https://gitlab.com"  # or self-hosted
  token: "your-personal-access-token"
  username: "your-gitlab-username"
  
  # Project filters
  projects:
    - "your-username/project-name"
    - "group/subgroup/project"
    
  # MR filters
  mergeRequestFilters:
    - name: "My MRs"
      query: "author_username=@me&state=opened"
    - name: "Review Requests"
      query: "reviewer_username=@me&state=opened"
```

### Bitbucket Configuration

```yaml
bitbucket:
  enabled: true
  baseUrl: "https://api.bitbucket.org"
  apiToken: "your-atlassian-api-token"
  email: "your-email@company.com"
  username: "your-bitbucket-username"
  
  # Workspace configuration
  workspaces:
    - "your-workspace-name"
    - "team-workspace"
  
  # Display settings
  showDrafts: true
  showClosed: false
  maxResults: 50
```

**Note**: Bitbucket uses Atlassian API tokens. You can create one at [Atlassian API Tokens](https://id.atlassian.com/manage-profile/security/api-tokens).

## 🏠 Local Services Configuration

### Redirector Service

```yaml
redirector:
  enabled: true
  port: 80
  autoStart: true
  ssl:
    enabled: false
    certFile: ""
    keyFile: ""
    
  # Redirect rules
  redirects:
    localhost/jira:
      - path: "/"
        target: "https://your-company.atlassian.net"
        description: "Jira Dashboard"
        
    localhost/github:
      - path: "/"
        target: "https://github.com"
        description: "GitHub"
```

### Repository Management

```yaml
repositories:
  enabled: true
  scanInterval: 300  # seconds
  maxDepth: 5  # directory depth
  
  # Directory configuration
  directories:
    - path: "/Users/username/Projects"
      name: "Personal Projects"
      enabled: true
      recursive: true
      excludePatterns:
        - "node_modules"
        - ".git"
        - "dist"
        
    - path: "/Users/username/Work"
      name: "Work Projects"
      enabled: true
      recursive: true
```

## 📚 Bookmarks Configuration

```yaml
bookmarks:
  enabled: true
  
  # Categories
  categories:
    - name: "Development"
      icon: "code"
      color: "#3B82F6"
      description: "Development tools and environments"
      
    - name: "Production"
      icon: "server"
      color: "#EF4444"
      description: "Production environments"
      
    - name: "Documentation"
      icon: "book"
      color: "#10B981"
      description: "Documentation and resources"
  
  # Default bookmarks
  defaultBookmarks:
    - name: "Local Dev"
      url: "http://localhost:3000"
      category: "Development"
      icon: "code"
      description: "Local development server"
      
    - name: "GitHub"
      url: "https://github.com"
      category: "Development"
      icon: "github"
      description: "GitHub repositories"
```

## 🎨 Appearance Configuration

### Theme Settings

```yaml
appearance:
  theme: "dark"  # dark, light, auto
  accentColor: "#3B82F6"
  fontSize: "medium"  # small, medium, large
  compactMode: false
  
  # Custom CSS
  customCSS: ""
  
  # Animations
  animations:
    enabled: true
    duration: 200  # milliseconds
```

### Layout Configuration

```yaml
layout:
  sidebar:
    width: 250  # pixels
    collapsed: false
    position: "left"  # left, right
    
  content:
    maxWidth: 1200  # pixels
    padding: 20  # pixels
    
  navigation:
    sticky: true
    showBreadcrumbs: true
```

## 🔄 Cache Configuration

```yaml
cache:
  enabled: true
  ttl: 300  # seconds
  maxSize: 100  # MB
  cleanupInterval: 3600  # seconds
  
  # Cache strategies
  strategies:
    jira:
      ttl: 600  # 10 minutes
      maxItems: 1000
      
    github:
      ttl: 300  # 5 minutes
      maxItems: 500
      
    gitlab:
      ttl: 300  # 5 minutes
      maxItems: 500
      
    repositories:
      ttl: 1800  # 30 minutes
      maxItems: 100
```

## 🔒 Security Configuration

### Authentication

```yaml
security:
  # Token storage
  tokenStorage:
    method: "keychain"  # keychain, file, memory
    encryption: true
    
  # API security
  api:
    rateLimit: 100  # requests per minute
    timeout: 30  # seconds
    retries: 3
    
  # SSL/TLS
  ssl:
    verify: true
    caFile: ""
    certFile: ""
    keyFile: ""
```

## 📊 Performance Configuration

```yaml
performance:
  # Background tasks
  backgroundTasks:
    enabled: true
    interval: 300  # seconds
    maxConcurrent: 3
    
  # Data loading
  dataLoading:
    pagination: 50  # items per page
    lazyLoading: true
    preloadPages: 2
    
  # Memory management
  memory:
    maxHeapSize: 512  # MB
    gcInterval: 300  # seconds
```

## 🔧 Advanced Configuration

### Custom Integrations

```yaml
customIntegrations:
  - name: "Custom API"
    type: "rest"
    baseUrl: "https://api.example.com"
    headers:
      Authorization: "Bearer your-token"
    endpoints:
      - name: "Get Data"
        path: "/data"
        method: "GET"
```

### Webhooks

```yaml
webhooks:
  enabled: true
  port: 8080
  
  endpoints:
    - name: "GitHub Webhook"
      path: "/webhook/github"
      secret: "your-webhook-secret"
      events:
        - "push"
        - "pull_request"
```

## 🐛 Troubleshooting Configuration

### Common Issues

**Configuration not loading**
- Check file permissions
- Verify YAML syntax
- Check file location
- Restart application

**Integration errors**
- Verify credentials
- Check API endpoints
- Test network connectivity
- Review error logs

**Performance issues**
- Adjust cache settings
- Reduce scan intervals
- Limit data loading
- Monitor resource usage

### Configuration Validation

```bash
# Validate configuration
devbuddy config validate

# Test integrations
devbuddy config test

# Backup configuration
devbuddy config backup

# Restore configuration
devbuddy config restore
```

## 📝 Best Practices

### Security
- Use API tokens instead of passwords
- Store sensitive data securely
- Regular credential rotation
- Monitor access logs

### Performance
- Optimize cache settings
- Limit unnecessary API calls
- Use appropriate scan intervals
- Monitor resource usage

### Maintenance
- Regular configuration backups
- Version control for configs
- Document custom settings
- Test configuration changes

---

**Next**: [Troubleshooting](configuration/Troubleshooting) | [Import/Export](configuration/Import-Export)
