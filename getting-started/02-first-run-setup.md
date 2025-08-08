# 02. First Run Setup

When you first launch DevBuddy, you'll be guided through the initial configuration process. This guide will help you set up all the essential features.

## Initial Setup Flow

### 1. Welcome Screen

DevBuddy will automatically redirect you to the configuration page on first run. Here you'll see:

- **Welcome message** with setup instructions
- **Configuration sections** for each integration
- **App settings** for general preferences

### 2. Configure Bookmarks

Start with local bookmarks for quick access to your development environments:

```yaml
bookmarks:
  - name: "dev/local"
    url: "http://localhost:3000"
    icon: "rocket"
    description: "Local development environment"
  
  - name: "staging"
    url: "https://staging.yourapp.com"
    icon: "server"
    description: "Staging environment"
  
  - name: "production"
    url: "https://yourapp.com"
    icon: "globe"
    description: "Production environment"
```

**Available Icons:**
- `rocket` - For local development
- `server` - For staging environments
- `globe` - For production environments
- `jira` - For Jira links
- `github` - For GitHub links
- `gitlab` - For GitLab links

### 3. Set up Local Redirects

Configure custom domain redirects for quick access to external services:

```yaml
localhost:
  jira: "https://jira.atlassian.net"
  github: "https://github.com"
  gitlab: "https://gitlab.com"
  staging: "https://staging.yourapp.com"
  prod: "https://yourapp.com"
```

**How it works:**
- `http://localhost:10000/jira` → `https://jira.atlassian.net`
- `http://localhost:10000/github` → `https://github.com`
- The redirector server starts automatically

### 4. Configure Repository Management

Set up local repository scanning:

```yaml
repositories:
  enabled: true
  paths: ["~/projects", "~/workspace"]
  scanInterval: 300
```

**Supported Path Formats:**
- Home directory: `~/projects`, `~/workspace`
- Absolute paths: `/Users/username/projects`
- Relative paths: `./repos`, `../workspace`

### 5. Set up Integrations

#### Jira Integration

1. **Enable Jira** in the configuration
2. **Add your Jira base URL** (e.g., `https://company.atlassian.net`)
3. **Create an API token** in your Jira profile settings
4. **Add your username** and project keys
5. **Configure status filtering** to show only relevant issues

#### GitHub Integration

1. **Enable GitHub** in the configuration
2. **Create a Personal Access Token** with `repo` and `read:org` scopes
3. **Add your username** and organizations
4. **Save configuration**

#### GitLab Integration

1. **Enable GitLab** in the configuration
2. **Add your GitLab instance URL** (default: `https://gitlab.com`)
3. **Create an Access Token** with `read_api` scope
4. **Add your username**
5. **Save configuration**

### 6. App Settings

Configure general application preferences:

```yaml
app:
  theme: "dark"                    # "dark" or "light"
  autoStart: false                 # Start with system
  notifications: true              # Enable notifications
  backgroundRefresh: true          # Auto-refresh data
  updateInterval: 300              # Refresh interval (seconds)
  redirectorPort: 10000           # Redirector server port
  defaultEditor: "vscode"         # "vscode" or "cursor"
```

## Configuration File Location

All configuration files are stored in `~/.devbuddy/`:

- `config.yaml` - Main configuration (Jira, GitHub, GitLab, App settings)
- `bookmarks.yaml` - Local bookmarks configuration
- `redirects.yaml` - Local redirects configuration
- `backups/` - Automatic backup directory for import operations

## Testing Your Setup

### Test Local Redirects

1. **Start DevBuddy** (redirector server starts automatically)
2. **Visit** `http://localhost:10000/jira` in your browser
3. **Verify** you're redirected to your Jira instance

### Test Repository Management

1. **Go to Repositories page**
2. **Verify** your configured directories are scanned
3. **Click on a repository** to view details
4. **Test** opening in editor or file explorer

### Test Integrations

1. **Go to Home page** - check integration status cards
2. **Navigate to each integration** - verify data loads correctly
3. **Test search and filtering** - ensure functionality works

## Next Steps

After completing the initial setup:

1. **Explore the Home dashboard** - see integration status and recent activity
2. **Customize Jira status filtering** - configure which issues to show/hide
3. **Set up keyboard shortcuts** - learn the navigation shortcuts
4. **Configure import/export** - backup your configuration

## Troubleshooting

### Common Setup Issues

#### Redirects Not Working
- Check if redirector server is running
- Verify port 10000 is not in use
- Check configuration syntax

#### Integrations Not Loading
- Verify API tokens are correct
- Check network connectivity
- Review error messages in the UI

#### Repository Scanning Issues
- Verify directory paths exist
- Check file permissions
- Ensure directories contain Git repositories

### Getting Help

If you encounter issues during setup:

1. Check the [Configuration Guide](configuration/Configuration.md)
2. Review the [API Reference](reference/API-Reference.md)
3. Check application logs in `~/.devbuddy/logs/`
4. Open an issue on the project repository

## Configuration Import/Export

Once configured, you can:

- **Export configuration** for backup or sharing
- **Import configuration** from other installations
- **Automatic backups** before each import operation

See [Configuration Guide](configuration/Configuration.md) for detailed information.
