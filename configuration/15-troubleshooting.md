# Troubleshooting

## 🔧 Overview

This guide helps you resolve common issues with DevBuddy. If you encounter problems, start here for quick solutions and diagnostic steps.

## 🚨 Common Issues

### Application Won't Start

**Symptoms**
- Application doesn't launch
- Blank screen appears
- Error message on startup

**Solutions**
1. **Check System Requirements**
   - macOS 10.14+ / Windows 10+ / Linux
   - Node.js 16+ installed
   - Sufficient disk space (100MB+)

2. **Clear Application Data**
   ```bash
   # macOS
   rm -rf ~/Library/Application\ Support/DevBuddy
   
   # Windows
   rmdir /s "%APPDATA%\DevBuddy"
   
   # Linux
   rm -rf ~/.config/DevBuddy
   ```

3. **Reinstall Application**
   - Download latest version
   - Uninstall completely
   - Install fresh copy

### Integration Connection Issues

**Jira Connection Problems**

**Symptoms**
- "Connection failed" errors
- Authentication errors
- Data not loading

**Solutions**
1. **Verify Credentials**
   - Check username/email format
   - Verify API token is valid
   - Test token in browser

2. **Check Network**
   - Test internet connection
   - Verify Jira URL accessibility
   - Check firewall settings

3. **API Token Issues**
   ```bash
   # Generate new token
   1. Go to Jira Settings > Security > API tokens
   2. Create new token
   3. Update configuration
   ```

**GitHub Connection Problems**

**Symptoms**
- Authentication failures
- Repository access denied
- Rate limit errors

**Solutions**
1. **Token Permissions**
   - Ensure token has correct scopes
   - Check token expiration
   - Verify username matches token

2. **Rate Limiting**
   - Reduce API call frequency
   - Implement caching
   - Use conditional requests

3. **Repository Access**
   - Verify repository permissions
   - Check organization access
   - Contact repository admin

**GitLab Connection Problems**

**Symptoms**
- Self-hosted instance issues
   - Custom URL not working
   - SSL certificate errors
   - Authentication failures

**Solutions**
1. **URL Configuration**
   - Verify GitLab instance URL
   - Check SSL certificate validity
   - Test API endpoint accessibility

2. **Authentication**
   - Generate new access token
   - Verify token scopes
   - Test token with curl

### Local Services Issues

**Redirector Server Problems**

**Symptoms**
- Server won't start
- Redirects not working
- Port conflicts

**Solutions**
1. **Port Issues**
   ```bash
   # Check port usage
   lsof -i :80
   
   # Kill conflicting process
   sudo kill -9 <PID>
   ```

2. **Permission Issues**
   ```bash
   # Run as administrator
   sudo devbuddy
   
   # Check file permissions
   ls -la ~/.devbuddy/
   ```

3. **Configuration Issues**
   - Verify redirect rules
   - Check `/etc/hosts` file
   - Test redirect URLs

**Repository Scanning Issues**

**Symptoms**
- Repositories not found
- Slow scanning
- Missing repositories

**Solutions**
1. **Directory Permissions**
   ```bash
   # Check directory access
   ls -la /path/to/repositories
   
   # Fix permissions
   chmod 755 /path/to/repositories
   ```

2. **Scan Configuration**
   - Verify directory paths
   - Check exclusion patterns
   - Adjust scan depth

3. **Performance Issues**
   - Reduce scan frequency
   - Exclude large directories
   - Use SSD storage

### Performance Issues

**Slow Application**

**Symptoms**
- High CPU usage
- Slow response times
- Memory leaks

**Solutions**
1. **Resource Monitoring**
   ```bash
   # Check resource usage
   top -p $(pgrep DevBuddy)
   
   # Monitor memory
   ps aux | grep DevBuddy
   ```

2. **Cache Management**
   - Clear application cache
   - Reduce cache size
   - Optimize cache TTL

3. **Background Tasks**
   - Disable unnecessary services
   - Reduce update frequency
   - Limit concurrent operations

**Memory Issues**

**Symptoms**
- High memory usage
- Application crashes
- Slow performance

**Solutions**
1. **Memory Optimization**
   - Restart application
   - Clear cache
   - Reduce data loading

2. **Configuration Tuning**
   ```yaml
   performance:
     memory:
       maxHeapSize: 512  # MB
       gcInterval: 300   # seconds
   ```

### Data Sync Issues

**Configuration Not Saving**

**Symptoms**
- Settings not persisted
- Configuration resets
- File permission errors

**Solutions**
1. **File Permissions**
   ```bash
   # Check config file
   ls -la ~/.devbuddy/config.yaml
   
   # Fix permissions
   chmod 644 ~/.devbuddy/config.yaml
   ```

2. **File Corruption**
   - Backup configuration
   - Delete corrupted file
   - Restore from backup

**Cache Problems**

**Symptoms**
- Stale data displayed
- Cache not updating
- Inconsistent information

**Solutions**
1. **Clear Cache**
   ```bash
   # Clear application cache
   rm -rf ~/.devbuddy/cache/*
   
   # Restart application
   ```

2. **Cache Configuration**
   ```yaml
   cache:
     enabled: true
     ttl: 300  # seconds
     maxSize: 100  # MB
   ```

## 🔍 Diagnostic Tools

### Log Files

**Application Logs**
```bash
# macOS
tail -f ~/Library/Logs/DevBuddy/main.log

# Windows
type "%APPDATA%\DevBuddy\logs\main.log"

# Linux
tail -f ~/.local/share/DevBuddy/logs/main.log
```

**Error Logs**
```bash
# Check error logs
grep -i error ~/.devbuddy/logs/*.log

# Check warning logs
grep -i warning ~/.devbuddy/logs/*.log
```

### Debug Mode

**Enable Debug Logging**
```yaml
logging:
  level: "debug"
  file: "debug.log"
  console: true
```

**Debug Commands**
```bash
# Start in debug mode
devbuddy --debug

# Verbose logging
devbuddy --verbose

# Test mode
devbuddy --test
```

### Network Diagnostics

**Test API Connections**
```bash
# Test Jira API
curl -H "Authorization: Bearer YOUR_TOKEN" \
     https://your-company.atlassian.net/rest/api/2/myself

# Test GitHub API
curl -H "Authorization: token YOUR_TOKEN" \
     https://api.github.com/user

# Test GitLab API
curl -H "PRIVATE-TOKEN: YOUR_TOKEN" \
     https://gitlab.com/api/v4/user
```

## 🛠️ Advanced Troubleshooting

### System Integration Issues

**macOS Issues**
- Gatekeeper blocking
- Security permissions
- System integrity protection

**Windows Issues**
- Antivirus blocking
- Windows Defender
- User Account Control

**Linux Issues**
- Package dependencies
- Library conflicts
- Desktop environment issues

### Development Environment

**Build Issues**
```bash
# Clean build
npm run clean
npm install
npm run build

# Check dependencies
npm audit
npm outdated
```

**Runtime Issues**
```bash
# Check Node.js version
node --version

# Check npm version
npm --version

# Verify Electron
npx electron --version
```

## 📞 Getting Help

### Before Contacting Support

1. **Check Documentation**
   - Review relevant guides
   - Search known issues
   - Check FAQ section

2. **Gather Information**
   - Application version
   - Operating system
   - Error messages
   - Log files

3. **Reproduce Issue**
   - Document steps
   - Note environment
   - Capture screenshots

### Support Channels

**GitHub Issues**
- Bug reports
- Feature requests
- Documentation issues

**Community Support**
- Discussion forum
- Stack Overflow
- Reddit community

**Direct Support**
- Email support
- Live chat (if available)
- Priority support (premium)

## 🔄 Recovery Procedures

### Complete Reset

**Backup Configuration**
```bash
# Backup current config
cp ~/.devbuddy/config.yaml ~/.devbuddy/config.yaml.backup

# Backup bookmarks
cp ~/.devbuddy/bookmarks.json ~/.devbuddy/bookmarks.json.backup
```

**Reset Application**
```bash
# Stop application
pkill -f DevBuddy

# Remove data directory
rm -rf ~/.devbuddy

# Reinstall application
# Download and install fresh copy
```

### Data Recovery

**Restore Configuration**
```bash
# Restore from backup
cp ~/.devbuddy/config.yaml.backup ~/.devbuddy/config.yaml

# Restore bookmarks
cp ~/.devbuddy/bookmarks.json.backup ~/.devbuddy/bookmarks.json
```

**Import/Export**
- Use configuration export
- Import from backup file
- Restore from cloud sync

---

**Next**: [Import/Export](configuration/Import-Export) | [Logs & Debugging](reference/Logs-Debugging)
