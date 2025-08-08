# Logs & Debugging

## 🔍 Overview

DevBuddy provides comprehensive logging and debugging capabilities to help you troubleshoot issues, monitor application performance, and understand system behavior.

## 📋 Log Types

### Application Logs

**Main Application Log**
- Application startup/shutdown
- Configuration loading
- Error handling
- Performance metrics

**Renderer Process Log**
- UI interactions
- Component lifecycle
- State changes
- User actions

**Main Process Log**
- System integration
- File operations
- Network requests
- Background tasks

### Integration Logs

**Jira Integration**
- API requests/responses
- Authentication events
- Data synchronization
- Error handling

**GitHub Integration**
- API rate limiting
- Repository access
- Pull request operations
- Webhook events

**GitLab Integration**
- Project access
- Merge request operations
- Pipeline monitoring
- Authentication events

### Service Logs

**Redirector Service**
- Server startup/shutdown
- Request handling
- Redirect operations
- Error responses

**Repository Service**
- Directory scanning
- Git operations
- File system access
- Performance metrics

## 📁 Log Locations

### macOS
```bash
# Application logs
~/Library/Logs/DevBuddy/main.log
~/Library/Logs/DevBuddy/renderer.log

# Configuration logs
~/.devbuddy/logs/app.log
~/.devbuddy/logs/error.log
~/.devbuddy/logs/debug.log
```

### Windows
```bash
# Application logs
%APPDATA%\DevBuddy\logs\main.log
%APPDATA%\DevBuddy\logs\renderer.log

# Configuration logs
%USERPROFILE%\.devbuddy\logs\app.log
%USERPROFILE%\.devbuddy\logs\error.log
%USERPROFILE%\.devbuddy\logs\debug.log
```

### Linux
```bash
# Application logs
~/.local/share/DevBuddy/logs/main.log
~/.local/share/DevBuddy/logs/renderer.log

# Configuration logs
~/.devbuddy/logs/app.log
~/.devbuddy/logs/error.log
~/.devbuddy/logs/debug.log
```

## 🔧 Log Configuration

### Log Levels

**Available Levels**
- `error` - Only error messages
- `warn` - Warnings and errors
- `info` - Information, warnings, and errors
- `debug` - All messages including debug
- `trace` - Very detailed debugging

**Configuration**
```yaml
logging:
  level: "info"
  file: "app.log"
  console: true
  maxSize: 10  # MB
  maxFiles: 5
  format: "json"  # json, text
```

### Log Rotation

**Automatic Rotation**
- Size-based rotation (10MB default)
- Time-based rotation (daily)
- Compression of old logs
- Automatic cleanup

**Manual Rotation**
```bash
# Rotate logs manually
devbuddy logs rotate

# Clean old logs
devbuddy logs clean --older-than 30d
```

## 🔍 Debugging Tools

### Debug Mode

**Enable Debug Mode**
```bash
# Start with debug logging
devbuddy --debug

# Verbose output
devbuddy --verbose

# Test mode
devbuddy --test
```

**Debug Configuration**
```yaml
debug:
  enabled: true
  level: "debug"
  file: "debug.log"
  console: true
  performance: true
  network: true
```

### Performance Monitoring

**Performance Logs**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "info",
  "category": "performance",
  "message": "API request completed",
  "duration": 1250,
  "endpoint": "/api/jira/issues",
  "status": 200
}
```

**Memory Usage**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "info",
  "category": "memory",
  "message": "Memory usage report",
  "heapUsed": 45.2,
  "heapTotal": 64.0,
  "external": 12.8
}
```

### Network Debugging

**API Request Logs**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "debug",
  "category": "network",
  "message": "API request",
  "method": "GET",
  "url": "https://api.github.com/user",
  "headers": {
    "Authorization": "token [REDACTED]",
    "User-Agent": "DevBuddy/1.0.0"
  }
}
```

**Response Logs**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "debug",
  "category": "network",
  "message": "API response",
  "status": 200,
  "duration": 450,
  "size": 1024
}
```

## 🛠️ Debugging Commands

### Log Commands

**View Logs**
```bash
# View main log
devbuddy logs show

# View specific log
devbuddy logs show --file error.log

# Follow log in real-time
devbuddy logs follow

# Search logs
devbuddy logs search "error"
```

**Log Analysis**
```bash
# Get log statistics
devbuddy logs stats

# Find errors
devbuddy logs errors

# Performance analysis
devbuddy logs performance

# Network analysis
devbuddy logs network
```

### Debug Commands

**System Information**
```bash
# Show system info
devbuddy debug system

# Show configuration
devbuddy debug config

# Show integrations
devbuddy debug integrations

# Show services
devbuddy debug services
```

**Health Checks**
```bash
# Check application health
devbuddy debug health

# Test integrations
devbuddy debug test-integrations

# Test services
devbuddy debug test-services

# Performance test
devbuddy debug performance
```

## 📊 Log Analysis

### Error Analysis

**Common Error Patterns**
```bash
# Find authentication errors
grep -i "auth\|token\|login" ~/.devbuddy/logs/error.log

# Find network errors
grep -i "network\|connection\|timeout" ~/.devbuddy/logs/error.log

# Find file system errors
grep -i "file\|permission\|access" ~/.devbuddy/logs/error.log
```

**Error Statistics**
```bash
# Count error types
grep -o "ERROR.*" ~/.devbuddy/logs/error.log | sort | uniq -c

# Find most common errors
grep "ERROR" ~/.devbuddy/logs/error.log | cut -d' ' -f4- | sort | uniq -c | sort -nr
```

### Performance Analysis

**Response Time Analysis**
```bash
# Find slow requests
grep "duration" ~/.devbuddy/logs/performance.log | awk '$NF > 1000'

# Average response times
grep "duration" ~/.devbuddy/logs/performance.log | awk '{sum+=$NF; count++} END {print sum/count}'
```

**Memory Usage Analysis**
```bash
# Track memory usage over time
grep "memory" ~/.devbuddy/logs/performance.log | awk '{print $1, $NF}'

# Find memory spikes
grep "memory" ~/.devbuddy/logs/performance.log | awk '$NF > 100'
```

## 🔧 Advanced Debugging

### Custom Debugging

**Custom Log Messages**
```javascript
// Add custom debug messages
console.debug('Custom debug message', { data: 'value' });

// Log with context
logger.debug('API call', { endpoint: '/api/issues', params: { status: 'open' } });
```

**Debug Hooks**
```javascript
// Debug component lifecycle
useEffect(() => {
  console.debug('Component mounted', { props, state });
  return () => console.debug('Component unmounted');
}, []);
```

### Integration Debugging

**Jira Debugging**
```bash
# Test Jira connection
devbuddy debug jira --test-connection

# Debug Jira API calls
devbuddy debug jira --verbose

# Check Jira permissions
devbuddy debug jira --check-permissions
```

**GitHub Debugging**
```bash
# Test GitHub connection
devbuddy debug github --test-connection

# Debug GitHub API calls
devbuddy debug github --verbose

# Check rate limits
devbuddy debug github --rate-limits
```

## 📈 Monitoring

### Real-time Monitoring

**Live Log Monitoring**
```bash
# Monitor logs in real-time
tail -f ~/.devbuddy/logs/app.log | grep -E "(ERROR|WARN)"

# Monitor specific service
tail -f ~/.devbuddy/logs/app.log | grep "redirector"

# Monitor performance
tail -f ~/.devbuddy/logs/performance.log
```

**Alert System**
```yaml
alerts:
  errors:
    threshold: 5
    timeWindow: "5m"
    action: "notification"
  
  performance:
    threshold: 2000  # ms
    timeWindow: "1m"
    action: "log"
```

### Log Aggregation

**Centralized Logging**
- Send logs to external service
- Log aggregation tools
- Monitoring dashboards
- Alert systems

**Log Export**
```bash
# Export logs for analysis
devbuddy logs export --format json --output logs.json

# Export specific time range
devbuddy logs export --start "2024-01-01" --end "2024-01-15"
```

## 🐛 Common Issues

### Log File Issues

**Log File Too Large**
```bash
# Rotate logs
devbuddy logs rotate

# Clean old logs
devbuddy logs clean --older-than 7d

# Compress logs
devbuddy logs compress
```

**Permission Issues**
```bash
# Fix log directory permissions
chmod 755 ~/.devbuddy/logs
chmod 644 ~/.devbuddy/logs/*.log

# Create log directory if missing
mkdir -p ~/.devbuddy/logs
```

### Debug Mode Issues

**Debug Mode Not Working**
- Check configuration
- Verify log level
- Check file permissions
- Restart application

**Performance Impact**
- Disable unnecessary logging
- Use appropriate log level
- Monitor resource usage
- Optimize log format

---

**Next**: [Performance Optimization](reference/Performance-Optimization) | [Development Guide](development/Development-Guide)
