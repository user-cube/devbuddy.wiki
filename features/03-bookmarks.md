# Bookmarks Management

## 📚 Overview

DevBuddy's bookmark system allows you to organize and quickly access your development environments, tools, and frequently used resources.

## ✨ Features

### 🏷️ **Organized Categories**
- Group bookmarks by project, environment, or purpose
- Custom icons for visual identification
- Color-coded categories for quick recognition

### ⚡ **Quick Access**
- Keyboard shortcuts for instant navigation
- Search functionality across all bookmarks
- Recent bookmarks for quick access

### 🔧 **Customization**
- Custom icons and descriptions
- Flexible categorization system
- Import/export capabilities

## 🚀 Getting Started

### Adding Your First Bookmark

1. **Navigate to Bookmarks** - Click on the Bookmarks section in the sidebar
2. **Add New Bookmark** - Click the "+" button to create a new bookmark
3. **Configure Details**:
   - **Name**: Descriptive name for your bookmark
   - **URL**: The target URL (supports local and remote URLs)
   - **Category**: Choose or create a category
   - **Icon**: Select from available icons or use custom
   - **Description**: Optional description for context

### Example Bookmarks

```yaml
# Development Environments
- name: "Local Dev"
  url: "http://localhost:3000"
  category: "Development"
  icon: "code"

# Staging Environment
- name: "Staging"
  url: "https://staging.myapp.com"
  category: "Environments"
  icon: "server"

# Production
- name: "Production"
  url: "https://myapp.com"
  category: "Environments"
  icon: "globe"
```

## 🎯 Use Cases

### For Developers
- **Local Development** - Quick access to local servers
- **Documentation** - Links to project docs and APIs
- **Tools** - Development tools and utilities

### For Teams
- **Shared Environments** - Team-wide access to staging/production
- **Project Resources** - Shared project links and resources
- **Onboarding** - New team member resources

### For DevOps
- **Monitoring** - Links to monitoring dashboards
- **Deployment** - CI/CD pipeline access
- **Infrastructure** - Server management tools

## ⚙️ Configuration

### Categories Management
- Create custom categories for your workflow
- Reorganize bookmarks between categories
- Delete unused categories

### Keyboard Shortcuts
- `Ctrl/Cmd + B` - Open bookmarks
- `Ctrl/Cmd + Shift + B` - Add new bookmark
- `Ctrl/Cmd + K` - Search bookmarks

### Import/Export
- Export bookmarks for backup
- Import bookmarks from other systems
- Share bookmark configurations with team

## 🔧 Advanced Features

### Custom Icons
- Choose from built-in icon library
- Upload custom icons
- Use emoji as icons

### URL Templates
- Use variables in URLs
- Dynamic bookmark generation
- Environment-specific URLs

### Integration
- Sync with browser bookmarks
- Import from other tools
- API integration for automation

## 🐛 Troubleshooting

### Common Issues

**Bookmark not opening**
- Check if the URL is correct
- Verify network connectivity
- Ensure the target service is running

**Icons not displaying**
- Check icon file format (PNG/SVG recommended)
- Verify file size (max 1MB)
- Clear cache and reload

**Categories not saving**
- Check file permissions
- Verify configuration file integrity
- Restart the application

### Getting Help
- Check the [Troubleshooting](Troubleshooting) guide
- Review [Configuration](Configuration) settings
- Check application logs for errors

---

**Next**: [Local Redirects](features/Redirects) | [Repository Management](features/Repositories)
