# Repository Management

## 📁 Overview

DevBuddy's repository management system allows you to scan, organize, and manage your local Git repositories. Get insights into your codebase, track changes, and access repositories quickly.

## ✨ Features

### 🔍 **Smart Scanning**
- Automatic directory scanning for Git repositories
- Recursive folder discovery
- Real-time repository detection

### 📊 **Repository Insights**
- Commit history and statistics
- Branch information
- File change tracking
- Repository health metrics

### ⚡ **Quick Access**
- One-click repository opening
- File explorer integration
- Terminal access
- IDE integration

## 🚀 Getting Started

### Initial Setup

1. **Configure Directories** - Add directories to scan for repositories
2. **Start Scanning** - Begin automatic repository discovery
3. **Review Results** - Browse discovered repositories

### Directory Configuration

```yaml
# Example configuration
directories:
  - path: "/Users/username/Projects"
    name: "Personal Projects"
    enabled: true
  
  - path: "/Users/username/Work"
    name: "Work Projects"
    enabled: true
    
  - path: "/Users/username/OpenSource"
    name: "Open Source"
    enabled: false
```

## 🎯 Use Cases

### Development Workflow
- **Project Overview** - See all your repositories at a glance
- **Quick Navigation** - Jump between projects instantly
- **Status Monitoring** - Track repository health and activity

### Team Collaboration
- **Shared Repositories** - Access team repositories
- **Project Discovery** - Find relevant projects quickly
- **Onboarding** - New team members get instant access

### Code Management
- **Repository Health** - Monitor repository status
- **Change Tracking** - Track recent commits and changes
- **Branch Management** - Overview of active branches

## ⚙️ Configuration

### Directory Management

**Adding Directories**
- Browse and select directories
- Set custom names for organization
- Enable/disable scanning per directory

**Scanning Options**
- Recursive scanning (subdirectories)
- File type filtering
- Exclusion patterns
- Scan frequency settings

### Repository Display

**View Options**
- Grid view (folders)
- List view (detailed)
- Compact view (minimal)

**Sorting Options**
- Name (alphabetical)
- Last modified
- Size
- Activity level

### Integration Settings

**External Tools**
- Default IDE/editor
- Terminal application
- File explorer
- Git GUI tools

## 🔧 Advanced Features

### Repository Analytics

**Commit Statistics**
- Total commits
- Recent activity
- Author distribution
- File change patterns

**Branch Information**
- Active branches
- Default branch
- Branch protection status
- Merge status

**Repository Health**
- Repository size
- Clone time
- Performance metrics
- Issue indicators

### Search and Filtering

**Search Options**
- Repository name
- Description
- Tags/labels
- File contents

**Filtering**
- By directory
- By repository type
- By activity level
- By size

### Git Operations

**Quick Actions**
- Open in terminal
- Open in file explorer
- Open in IDE
- Clone repository

**Git Status**
- Working directory status
- Staged changes
- Uncommitted changes
- Remote status

## 📊 Repository Insights

### Activity Dashboard

**Recent Activity**
- Latest commits
- Recent branches
- File changes
- Merge requests

**Statistics Overview**
- Total repositories
- Active projects
- Storage usage
- Activity trends

### Performance Metrics

**Repository Performance**
- Clone time
- Fetch time
- Push time
- Overall health score

**Storage Analysis**
- Repository sizes
- Largest repositories
- Storage trends
- Cleanup recommendations

## 🔍 Search and Discovery

### Smart Search

**Search Features**
- Fuzzy matching
- Autocomplete
- Search history
- Saved searches

**Advanced Filters**
- Date ranges
- File types
- Repository types
- Activity levels

### Repository Discovery

**Recommendations**
- Similar repositories
- Related projects
- Popular repositories
- Recently accessed

**Organization**
- Custom tags
- Categories
- Favorites
- Collections

## 🐛 Troubleshooting

### Common Issues

**Repositories not found**
- Check directory permissions
- Verify Git repository structure
- Clear cache and rescan
- Check exclusion patterns

**Slow scanning**
- Reduce scan depth
- Exclude large directories
- Optimize scan frequency
- Check system resources

**Integration not working**
- Verify tool paths
- Check permissions
- Update configuration
- Restart application

### Performance Optimization

**Scanning Performance**
- Limit scan depth
- Exclude unnecessary directories
- Optimize scan intervals
- Use SSD storage

**Memory Usage**
- Limit repository cache
- Clear old data
- Optimize display options
- Monitor resource usage

### Getting Help
- Check the [Troubleshooting](Troubleshooting) guide
- Review configuration settings
- Check application logs

## 🔄 Automation

### Scheduled Tasks
- Automatic repository updates
- Health checks
- Statistics generation
- Cleanup operations

### Integration APIs
- REST API access
- Webhook support
- External tool integration
- Custom automation scripts

---

**Next**: [Jira Integration](features/Jira) | [GitHub Integration](features/GitHub)
