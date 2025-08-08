# DevBuddy - Development Workflow Assistant

A modern desktop application to streamline your development workflow. Built with Electron, React, and Tailwind CSS, DevBuddy provides quick access to your development tools, bookmarks, project information, and local repositories with intelligent caching and background data management.

## 🚀 Quick Start

```bash
# Clone and install
git clone https://github.com/user-cube/devbuddy
cd devbuddy
npm install

# Development
npm run dev

# Production
npm start
```

## ✨ Key Features

- **🔗 Local Redirects**: Custom domain redirects (e.g., `localhost/jira` → `jira.atlassian.net`)
- **📚 Local Bookmarks**: Quick access to development environments
- **📁 Repository Management**: Scan and manage local Git repositories
- **🎯 Jira Integration**: View and manage tasks with custom status filtering
- **🐙 GitHub Integration**: Monitor pull requests and reviews
- **🦊 GitLab Integration**: Track merge requests
- **⚡ Smart Caching**: Intelligent cache management with background refresh
- **🎨 Modern UI**: Beautiful, responsive design with dark/light themes

## 🏗️ Architecture

DevBuddy follows a modular component architecture with all major components refactored for maintainability:

| Component | Before | After | Reduction |
|-----------|--------|-------|-----------|
| GitLab | 565 lines | 145 lines | **74%** |
| Home | 982 lines | 375 lines | **62%** |
| Jira | 604 lines | 149 lines | **75%** |
| Redirects | 843 lines | 435 lines | **48%** |
| Repositories | 1070 lines | 354 lines | **67%** |

## 📖 Documentation Index

### 1. Getting Started
- [01. Installation Guide](01-installation) - Complete installation and setup instructions
- [02. First Run Setup](02-first-run-setup) - Initial configuration and setup process

### 2. Features & Integrations
- [03. Bookmarks Management](03-bookmarks) - Quick access to development environments
- [04. Local Redirects](04-redirects) - Custom domain redirects setup and management
- [05. Repository Management](05-repositories) - Local Git repository scanning and management
- [06. Jira Integration](06-jira) - Jira issue management with custom status filtering
- [07. GitHub Integration](07-github) - Pull request monitoring and management
- [08. GitLab Integration](08-gitlab) - Merge request tracking and management

### 3. Development & Architecture
- [09. Project Organization](09-project-organization) - File organization and directory structure
- [10. Project Structure](10-project-structure) - Technical architecture and design patterns
- [11. Component Architecture](11-component-architecture) - Modular component design and patterns
- [12. Development Guide](12-development-guide) - Contributing to DevBuddy development

### 4. Configuration & Management
- [13. Configuration Guide](13-configuration) - Complete configuration options and settings
- [14. Import/Export](14-import-export) - Backup and restore configurations
- [15. Troubleshooting](15-troubleshooting) - Common issues and solutions

### 5. Reference & Advanced
- [16. API Reference](16-api-reference) - Complete API documentation
- [17. Logs & Debugging](17-logs-debugging) - Understanding application logs and debugging
- [18. Performance Optimization](18-performance-optimization) - Tips for optimal performance

## 🛠️ Technology Stack

- **Electron**: Desktop application framework
- **React**: UI library with hooks and context
- **Tailwind CSS**: Utility-first CSS framework with dark theme support
- **Vite**: Build tool and dev server
- **Lucide React**: Icon library
- **React Router**: Client-side routing
- **js-yaml**: YAML configuration parsing
- **CairoSVG & Pillow**: Icon generation for multiple platforms