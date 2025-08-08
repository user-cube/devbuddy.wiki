# Welcome to DevBuddy Wiki

Welcome to the comprehensive documentation for DevBuddy, a modern desktop application designed to streamline your development workflow.

## 🚀 Quick Navigation

**[📋 Complete Documentation Index](Documentation-Index.md)** - Full organized index of all documentation

### 1. Getting Started
- **[01. Installation Guide](Installation.md)** - Complete installation and setup instructions
- **[02. First Run Setup](First-Run-Setup.md)** - Initial configuration and setup process
- **[03. Configuration Guide](Configuration.md)** - Understanding all configuration options

### 2. Features & Integrations
- **[04. Local Redirects](Local-Redirects.md)** - Custom domain redirects setup and management
- **[05. Local Bookmarks](Local-Bookmarks.md)** - Quick access to development environments
- **[06. Repository Management](Repository-Management.md)** - Local Git repository scanning and management
- **[07. Jira Integration](Jira-Integration.md)** - Jira issue management with custom status filtering
- **[08. GitHub Integration](GitHub-Integration.md)** - Pull request monitoring and management
- **[09. GitLab Integration](GitLab-Integration.md)** - Merge request tracking and management

### 3. Development & Architecture
- **[10. Project Organization](Project-Organization.md)** - Detailed project structure and file organization
- **[11. Project Structure](Project-Structure.md)** - Technical architecture and component breakdown
- **[12. Component Architecture](Component-Architecture.md)** - Modular component design and patterns
- **[13. Development Guide](Development-Guide.md)** - Contributing to DevBuddy development
- **[14. Building for Distribution](Building.md)** - Creating distributable packages

### 4. Configuration & Setup
- **[15. Configuration Reference](Configuration-Reference.md)** - Complete configuration options and settings
- **[16. API Setup Guide](API-Setup.md)** - Setting up integrations with external services
- **[17. Keyboard Shortcuts](Keyboard-Shortcuts.md)** - Navigation and productivity shortcuts

### 5. Troubleshooting & Support
- **[18. Common Issues](Common-Issues.md)** - Solutions for frequently encountered problems
- **[19. Logs & Debugging](Logs-Debugging.md)** - Understanding application logs and debugging
- **[20. Performance Optimization](Performance-Optimization.md)** - Tips for optimal performance

## 🏗️ Architecture Overview

DevBuddy follows a modular component architecture with all major components refactored for maintainability:

| Component | Before | After | Reduction |
|-----------|--------|-------|-----------|
| GitLab | 565 lines | 145 lines | **74%** |
| Home | 982 lines | 375 lines | **62%** |
| Jira | 604 lines | 149 lines | **75%** |
| Redirects | 843 lines | 435 lines | **48%** |
| Repositories | 1070 lines | 354 lines | **67%** |

## ✨ Key Features

- **🔗 Local Redirects**: Custom domain redirects (e.g., `localhost/jira` → `jira.atlassian.net`)
- **📚 Local Bookmarks**: Quick access to development environments
- **📁 Repository Management**: Scan and manage local Git repositories
- **🎯 Jira Integration**: View and manage tasks with custom status filtering
- **🐙 GitHub Integration**: Monitor pull requests and reviews
- **🦊 GitLab Integration**: Track merge requests
- **⚡ Smart Caching**: Intelligent cache management with background refresh
- **🎨 Modern UI**: Beautiful, responsive design with dark/light themes

## 🛠️ Technology Stack

- **Electron**: Desktop application framework
- **React**: UI library with hooks and context
- **Tailwind CSS**: Utility-first CSS framework with dark theme support
- **Vite**: Build tool and dev server
- **Lucide React**: Icon library
- **React Router**: Client-side routing
- **js-yaml**: YAML configuration parsing

## 📖 Getting Help

If you need assistance:

1. **Check the documentation** - Most questions are answered in these pages
2. **Review configuration** - Many issues are configuration-related
3. **Check logs** - Application logs are in `~/.devbuddy/logs/`
4. **Open an issue** - Report bugs or request features on the project repository

## 🔄 Recent Updates

- **Component Refactoring**: All major components have been refactored for better maintainability
- **Modular Architecture**: Consistent patterns across all components
- **Enhanced Documentation**: Comprehensive guides and references
- **Performance Improvements**: Optimized caching and background refresh