# Jira Integration

## 🎯 Overview

DevBuddy's Jira integration allows you to view, filter, and manage your Jira issues directly from the application. Track project progress, monitor issues, and stay updated on your team's work.

## ✨ Features

### 📋 **Issue Management**
- View all your assigned issues
- Filter by status, priority, and type
- Quick status updates
- Issue creation and editing

### 🔍 **Smart Filtering**
- Custom status filtering
- Priority-based filtering
- Project-specific views
- Advanced search capabilities

### 📊 **Project Insights**
- Issue statistics and metrics
- Project progress tracking
- Team workload overview
- Sprint planning support

## 🚀 Getting Started

### Initial Configuration

1. **Add Jira Instance** - Configure your Jira URL and credentials
2. **Set Up Authentication** - Use API token or username/password
3. **Configure Filters** - Set up custom status filters
4. **Test Connection** - Verify integration is working

### Configuration Example

```yaml
jira:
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
```

## 🎯 Use Cases

### Daily Workflow
- **Morning Review** - Check assigned issues and priorities
- **Status Updates** - Update issue progress throughout the day
- **End-of-Day** - Review completed work and plan next day

### Project Management
- **Sprint Planning** - Review and assign issues
- **Progress Tracking** - Monitor sprint velocity
- **Blockers** - Identify and resolve blocking issues

### Team Collaboration
- **Shared Views** - Team-wide issue visibility
- **Dependencies** - Track issue dependencies
- **Communication** - Link issues to discussions

## ⚙️ Configuration

### Authentication

**API Token Method (Recommended)**
1. Generate API token in Jira
2. Use email + API token combination
3. Secure and revocable access

**Username/Password**
- Traditional authentication
- Less secure than API tokens
- May require 2FA setup

### Status Filtering

**Custom Status Filters**
- Create filters for different workflows
- JQL-based filtering
- Save frequently used queries

**Default Filters**
- My Issues
- In Progress
- Blocked
- Recently Updated

### Project Configuration

**Project Selection**
- Choose specific projects
- All projects access
- Project-specific filters

**Issue Types**
- Filter by issue types
- Custom type configurations
- Type-specific workflows

## 🔧 Advanced Features

### JQL Queries

**Custom JQL Examples**
```sql
-- My open issues
assignee = currentUser() AND status != Done

-- High priority issues
priority IN (High, Highest) AND status != Done

-- Issues due this week
due <= endOfWeek() AND status != Done

-- Recent activity
updated >= -7d ORDER BY updated DESC
```

**Saved Queries**
- Save frequently used JQL
- Quick access to complex filters
- Share queries with team

### Issue Actions

**Quick Updates**
- Status changes
- Priority updates
- Assignee changes
- Comment addition

**Bulk Operations**
- Multiple issue updates
- Batch status changes
- Mass assignment
- Bulk commenting

### Integration Features

**Git Integration**
- Link issues to commits
- Automatic issue transitions
- Branch naming conventions
- Pull request integration

**Time Tracking**
- Log work time
- Time estimates
- Time reporting
- Sprint velocity

## 📊 Analytics and Reporting

### Issue Statistics

**Overview Metrics**
- Total issues
- Issues by status
- Issues by priority
- Issues by assignee

**Trend Analysis**
- Issue creation trends
- Resolution time
- Velocity tracking
- Burndown charts

### Project Health

**Key Metrics**
- Sprint completion rate
- Average resolution time
- Blocked issue count
- Team velocity

**Health Indicators**
- Overdue issues
- High priority backlog
- Blocked work
- Resource allocation

## 🔄 Automation

### Workflow Automation

**Status Transitions**
- Automatic status updates
- Workflow triggers
- Custom automation rules
- Integration webhooks

**Notification Rules**
- Issue assignment notifications
- Status change alerts
- Due date reminders
- Custom notifications

### Integration APIs

**External Tools**
- Slack integration
- Email notifications
- Calendar integration
- Custom webhooks

**Development Tools**
- IDE integration
- Git hooks
- CI/CD integration
- Deployment tracking

## 🐛 Troubleshooting

### Common Issues

**Authentication Problems**
- Verify API token
- Check username/email
- Confirm Jira URL
- Test connection

**Permission Errors**
- Check user permissions
- Verify project access
- Review API scopes
- Contact Jira admin

**Data Sync Issues**
- Clear cache
- Refresh data
- Check network connection
- Verify JQL syntax

### Performance Optimization

**Data Loading**
- Limit issue count
- Use specific filters
- Optimize JQL queries
- Enable caching

**Network Issues**
- Check internet connection
- Verify Jira availability
- Monitor API limits
- Optimize request frequency

### Getting Help
- Check the [Troubleshooting](Troubleshooting) guide
- Review Jira API documentation
- Contact Jira support
- Check application logs

## 🔒 Security

### Data Protection
- Encrypted API communication
- Secure credential storage
- Local data encryption
- Privacy compliance

### Access Control
- User-specific access
- Project-level permissions
- Role-based filtering
- Audit logging

---

**Next**: [GitHub Integration](features/GitHub) | [GitLab Integration](features/GitLab)
