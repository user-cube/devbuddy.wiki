# Local Redirects

## 🔗 Overview

DevBuddy's local redirect system allows you to create custom domain redirects for quick access to external services and tools. This feature runs a local HTTP server that redirects requests to configured external URLs.

## ✨ Features

### 🌐 **Custom Domain Support**
- Create custom local domains (e.g., `localhost/jira`)
- Automatic `/etc/hosts` configuration
- Support for multiple domains and paths

### ⚡ **Quick Access**
- Instant redirects to external services
- No need to remember complex URLs
- Keyboard shortcuts for common redirects

### 🔧 **Flexible Configuration**
- Multiple redirects per domain
- Path-based routing
- Dynamic URL generation

## 🚀 Getting Started

### Basic Setup

1. **Enable Redirects** - Navigate to the Redirects section
2. **Start Server** - Click "Start Server" to begin
3. **Add First Redirect** - Create your first redirect rule

### Example Configuration

```yaml
# Development Tools
localhost/jira:
  - path: "/"
    target: "https://your-company.atlassian.net"
    description: "Jira Dashboard"

localhost/github:
  - path: "/"
    target: "https://github.com"
    description: "GitHub"

# Project-specific
localhost/myapp:
  - path: "/"
    target: "https://myapp.com"
    description: "Production App"
  - path: "/staging"
    target: "https://staging.myapp.com"
    description: "Staging Environment"
```

## 🎯 Use Cases

### Development Workflow
- **Issue Tracking** - `localhost/jira` → Jira dashboard
- **Code Management** - `localhost/github` → GitHub repositories
- **Documentation** - `localhost/docs` → Project documentation

### Environment Management
- **Production** - `localhost/prod` → Production environment
- **Staging** - `localhost/staging` → Staging environment
- **Development** - `localhost/dev` → Development environment

### Team Collaboration
- **Shared Tools** - Team-wide access to common tools
- **Onboarding** - New team members get instant access
- **Consistency** - Same URLs across all team members

## ⚙️ Configuration

### Server Management

**Starting the Server**
- Automatic startup with application
- Manual start/stop controls
- Port configuration (default: 80)

**Domain Configuration**
- Automatic `/etc/hosts` updates
- Manual domain management
- SSL certificate support

### Redirect Rules

**Path-based Routing**
```
localhost/tool → https://external-tool.com
localhost/tool/admin → https://external-tool.com/admin
localhost/tool/api → https://external-tool.com/api
```

**Dynamic URLs**
- Use environment variables
- Template-based URL generation
- Conditional redirects

### Security

**Access Control**
- Local network only
- Authentication support
- Rate limiting

**SSL/TLS**
- HTTPS redirect support
- Certificate management
- Secure connections

## 🔧 Advanced Features

### Custom Domains

**Multiple Domains**
```yaml
dev.local:
  - path: "/"
    target: "https://development.example.com"

staging.local:
  - path: "/"
    target: "https://staging.example.com"
```

**Subdomain Support**
```yaml
api.dev.local:
  - path: "/"
    target: "https://api.development.example.com"
```

### URL Templates

**Dynamic Redirects**
```yaml
localhost/project/{projectId}:
  - path: "/"
    target: "https://project-{projectId}.example.com"
```

**Environment Variables**
```yaml
localhost/app:
  - path: "/"
    target: "${APP_URL}"
```

### Integration

**Browser Integration**
- Browser extension support
- Auto-completion in address bar
- Bookmark synchronization

**API Access**
- REST API for management
- Webhook support
- Monitoring integration

## 🐛 Troubleshooting

### Common Issues

**Server won't start**
- Check if port 80 is available
- Verify administrator privileges
- Check firewall settings

**Redirects not working**
- Verify `/etc/hosts` configuration
- Check server status
- Clear browser cache

**Permission errors**
- Run as administrator
- Check file permissions
- Verify configuration files

### Server Logs

**Accessing Logs**
- View real-time server logs
- Error tracking and debugging
- Performance monitoring

**Common Error Messages**
- Port already in use
- Permission denied
- Invalid configuration

### Getting Help
- Check the [Troubleshooting](Troubleshooting) guide
- Review server configuration
- Check application logs

## 📊 Monitoring

### Server Status
- Real-time server status
- Connection monitoring
- Performance metrics

### Usage Statistics
- Redirect frequency
- Popular destinations
- Error rates

### Health Checks
- Automatic health monitoring
- Alert notifications
- Performance optimization

---

**Next**: [Repository Management](features/Repositories) | [Jira Integration](features/Jira)
