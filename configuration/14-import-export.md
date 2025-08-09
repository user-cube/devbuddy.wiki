# Import/Export

## 📤📥 Overview

DevBuddy's import/export functionality allows you to backup, restore, and share your configuration, bookmarks, and settings across different installations or team members.

## ✨ Features

### 🔄 **Configuration Backup**
- Export all settings and preferences
- Backup bookmarks and categories
- Save integration configurations
- Preserve custom redirects
- Backup tasks and task categories

### 📋 **Data Portability**
- Share configurations with team
- Migrate between installations
- Version control for settings
- Cross-platform compatibility

### 🔒 **Security**
- Encrypted export files
- Secure credential handling
- Selective data export
- Privacy protection

## 🚀 Getting Started

### Export Configuration

1. **Navigate to Configuration** - Go to the Configuration section
2. **Export Settings** - Click "Export Configuration"
3. **Choose Format** - Select JSON or YAML format
4. **Download File** - Save the export file

### Import Configuration

1. **Navigate to Configuration** - Go to the Configuration section
2. **Import Settings** - Click "Import Configuration"
3. **Select File** - Choose your export file
4. **Review Changes** - Preview what will be imported
5. **Confirm Import** - Apply the configuration

## 📁 Export Options

### Full Export

**Includes All Data**
```json
{
  "version": "1.0.0",
  "timestamp": "2024-01-15T10:30:00Z",
  "app": {
    "name": "DevBuddy",
    "version": "1.0.0",
    "theme": "dark"
  },
  "integrations": {
    "jira": { /* Jira configuration */ },
    "github": { /* GitHub configuration */ },
    "gitlab": { /* GitLab configuration */ }
  },
  "services": {
    "redirector": { /* Redirector configuration */ },
    "repositories": { /* Repository configuration */ }
  },
  "bookmarks": { /* Bookmarks and categories */ },
  "tasks": { /* Tasks and task categories */ },
  "cache": { /* Cache settings */ }
}
```

### Selective Export

**Choose Specific Data**
- ✅ Integrations only
- ✅ Bookmarks only
- ✅ Services only
- ✅ App settings only
- ✅ Custom combinations

### Export Formats

**JSON Format**
```json
{
  "bookmarks": [
    {
      "name": "Local Dev",
      "url": "http://localhost:3000",
      "category": "Development",
      "icon": "code"
    }
  ]
}
```

**YAML Format**
```yaml
bookmarks:
  - name: "Local Dev"
    url: "http://localhost:3000"
    category: "Development"
    icon: "code"
```

## 🔧 Import Options

### Import Modes

**Full Import**
- Replace all existing configuration
- Complete data replacement
- Backup current settings first

**Merge Import**
- Combine with existing data
- Resolve conflicts manually
- Preserve existing settings

**Selective Import**
- Import specific sections only
- Choose what to overwrite
- Keep other settings intact

### Conflict Resolution

**Automatic Resolution**
- Use newer timestamps
- Merge arrays and objects
- Preserve user preferences

**Manual Resolution**
- Show conflict dialog
- Choose which data to keep
- Preview changes before applying

## 📊 Data Types

### Configuration Data

**App Settings**
```yaml
app:
  theme: "dark"
  language: "en"
  fontSize: "medium"
  compactMode: false
```

**Integration Settings**
```yaml
integrations:
  jira:
    enabled: true
    url: "https://company.atlassian.net"
    username: "user@company.com"
    # Note: Tokens are not exported for security
```

**Service Configuration**
```yaml
services:
  redirector:
    enabled: true
    port: 80
    redirects:
      localhost/jira:
        - path: "/"
          target: "https://company.atlassian.net"
```

### Bookmarks Data

**Categories**
```yaml
categories:
  - name: "Development"
    icon: "code"
    color: "#3B82F6"
    description: "Development tools"
```

**Bookmarks**
```yaml
bookmarks:
  - name: "Local Dev"
    url: "http://localhost:3000"
    category: "Development"
    icon: "code"
    description: "Local development server"
```

### Cache Data

**Cache Configuration**
```yaml
cache:
  enabled: true
  ttl: 300
  maxSize: 100
  strategies:
    jira:
      ttl: 600
      maxItems: 1000
```

## 🔒 Security Considerations

### Credential Handling

**Sensitive Data**
- API tokens are NOT exported
- Passwords are NOT included
- Private keys are excluded
- Personal data is protected

**Secure Export**
```yaml
# Tokens are replaced with placeholders
integrations:
  jira:
    apiToken: "[REDACTED]"
  github:
    token: "[REDACTED]"
```

### Encryption

**Export Encryption**
- Optional password protection
- AES-256 encryption
- Secure key derivation
- File integrity verification

**Import Security**
- Validate file integrity
- Check file signatures
- Verify data format
- Sanitize imported data

## 🔄 Team Sharing

### Configuration Templates

**Team Templates**
```yaml
# Team development template
template:
  name: "Development Team"
  description: "Standard development setup"
  
  bookmarks:
    - name: "Staging"
      url: "https://staging.company.com"
      category: "Environments"
    
    - name: "Production"
      url: "https://app.company.com"
      category: "Environments"
  
  redirects:
    localhost/jira:
      - path: "/"
        target: "https://company.atlassian.net"
```

### Version Control

**Configuration Versioning**
- Track configuration changes
- Rollback to previous versions
- Compare configurations
- Merge team changes

**Git Integration**
```bash
# Track configuration in Git
git add ~/.devbuddy/config.yaml
git commit -m "Update DevBuddy configuration"

# Share with team
git push origin main
```

## 🐛 Troubleshooting

### Common Issues

**Import Failures**
- Check file format
- Verify file integrity
- Ensure compatibility
- Review error logs

**Export Problems**
- Check file permissions
- Verify disk space
- Ensure data accessibility
- Test export format

**Data Corruption**
- Validate export file
- Check file size
- Verify JSON/YAML syntax
- Use backup files

### Error Messages

**"Invalid file format"**
- Ensure correct file extension
- Check file content
- Verify export source
- Try different format

**"Version incompatible"**
- Update application
- Use compatible export
- Check version notes
- Contact support

**"Import failed"**
- Check file permissions
- Verify data integrity
- Review error details
- Try selective import

## 📈 Best Practices

### Regular Backups

**Automated Backups**
```bash
# Create backup script
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
devbuddy export --output "backup_$DATE.json"
```

**Scheduled Backups**
- Daily configuration backups
- Weekly full exports
- Monthly archive creation
- Yearly long-term storage

### Team Collaboration

**Shared Templates**
- Create team templates
- Document configuration
- Version control setup
- Regular updates

**Configuration Reviews**
- Review team changes
- Validate configurations
- Test imports
- Document updates

### Security Practices

**Credential Management**
- Never export tokens
- Use secure storage
- Regular token rotation
- Access control

**File Security**
- Encrypt sensitive exports
- Secure file storage
- Access logging
- Regular audits

## 🔧 Advanced Features

### API Integration

**Programmatic Export**
```bash
# Export via API
curl -X POST http://localhost:3000/api/export \
  -H "Content-Type: application/json" \
  -d '{"format": "json", "include": ["bookmarks"]}'
```

**Automated Imports**
```bash
# Import via API
curl -X POST http://localhost:3000/api/import \
  -H "Content-Type: application/json" \
  -F "file=@config.json"
```

### Custom Formats

**Custom Exporters**
- Create custom formats
- Integrate with tools
- Automated workflows
- External integrations

**Plugin System**
- Extend export capabilities
- Custom data processors
- Integration plugins
- Format converters

---

**Next**: [Logs & Debugging](reference/Logs-Debugging) | [Performance Optimization](reference/Performance-Optimization)
