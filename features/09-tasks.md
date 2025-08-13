# Tasks Management

DevBuddy includes a comprehensive task management system that allows you to organize your TODO items with categories, priorities, and advanced filtering capabilities.

## Overview

The Tasks feature provides:
- **Task Creation & Management**: Create, edit, and delete tasks with rich metadata
- **Category System**: Organize tasks into custom categories with colors and icons
- **Priority Levels**: Set urgency levels (Low, Medium, High, Urgent)
- **Advanced Filtering**: Filter by status, priority, category, and search terms
- **Statistics Dashboard**: View task completion rates and overview metrics
- **Due Date Management**: Set and track due dates with overdue notifications
- **Desktop Notifications**: Optional reminders at due time and configurable pre-reminders (5m, 10m, 15m, 30m, 1h, 1d)

## Getting Started

### Accessing Tasks

1. Open DevBuddy
2. Navigate to the **Tasks** section in the sidebar (📋 icon)
3. You'll see the main tasks dashboard with statistics and task list

### Creating Your First Task

1. Click the **"New Task"** button in the top-right corner
2. Fill in the task details:
   - **Title**: Required task name
   - **Description**: Optional detailed description
   - **Category**: Select from available categories (defaults to "General")
   - **Priority**: Choose from Low, Medium, High, or Urgent
   - **Due Date**: Optional deadline
   - **Tags**: Add custom tags for additional organization
3. Click **"Save"** to create the task

## Task Categories

### Default Category
- **General**: Default category for all tasks (cannot be deleted)

### Creating Custom Categories

1. Click **"New Category"** button in the top-right corner
2. Configure the category:
   - **Name**: Unique category name (required)
   - **Description**: Optional description
   - **Icon**: Choose from predefined emoji icons
   - **Color**: Select a color for visual identification
3. Click **"Save"** to create the category

### Category Management

- **Visual Indicators**: Categories appear as colored badges with icons
- **Duplicate Prevention**: System prevents creating categories with duplicate names
- **Category Stats**: View total number of categories in the statistics dashboard
- **Category Filtering**: Filter tasks by specific categories using visual buttons

## Task Properties

### Basic Information
- **Title**: Task name (required)
- **Description**: Detailed task description
- **Status**: Completed or Pending
- **Created Date**: Automatic timestamp
- **Updated Date**: Automatic timestamp

### Organization
- **Category**: Task grouping (General, Work, Personal, etc.)
- **Priority**: Urgency level (Low, Medium, High, Urgent)
- **Tags**: Custom labels for additional organization
- **Due Date**: Optional deadline with overdue tracking and reminders
  - Supports date and time
  - Pre-reminders: 5m, 10m, 15m, 30m, 1h, 1d (select multiple)
  - Overdue: notifies at due time and can repeat at a configured interval (App Settings)

### Visual Indicators
- **Priority Colors**: 
  - 🔴 Urgent (Red)
  - 🟠 High (Orange)
  - 🟡 Medium (Yellow)
  - 🟢 Low (Green)
- **Category Badges**: Colored badges with icons
- **Due Date Status**: 
  - Overdue tasks highlighted in red
  - Due today tasks highlighted in orange

## Task Management

### Creating Tasks
1. Click **"New Task"** button
2. Fill in task details
3. Select category and priority
4. Set optional due date and tags
5. Click **"Save"**

### Editing Tasks
1. Click the **⋮** menu on any task card
2. Select **"Edit"**
3. Modify task details
4. Click **"Save"**

### Completing Tasks
- Click the circle icon next to the task title
- Completed tasks are visually marked with strikethrough
- Completion status is automatically tracked

### Deleting Tasks
1. Click the **⋮** menu on any task card
2. Select **"Delete"**
3. Confirm deletion

## Filtering and Search

### Search Bar
- Search across task titles, descriptions, and tags
- Real-time filtering as you type

### Status Filters
- **All**: Show all tasks
- **Pending**: Show only incomplete tasks
- **Completed**: Show only completed tasks

### Priority Filters
- **All**: Show all priorities
- **Urgent**: Show urgent tasks only
- **High**: Show high priority tasks
- **Medium**: Show medium priority tasks
- **Low**: Show low priority tasks

### Category Filters
- **All Categories**: Show tasks from all categories
- **Specific Categories**: Visual buttons for each category with colors and icons
- **Active Filter Indicator**: Shows current category filter in header with remove option

## Statistics Dashboard

The tasks dashboard displays comprehensive statistics:

### Task Metrics
- **Total Tasks**: Overall task count
- **Completed**: Number of finished tasks
- **Pending**: Number of incomplete tasks
- **Overdue**: Tasks past their due date
- **Due Today**: Tasks due today
- **Categories**: Total number of categories

### Completion Rate
- Percentage of completed tasks
- Visual progress indicator

## Data Management

### Export/Import
Tasks and categories are automatically included in DevBuddy's export/import functionality:
- **Export**: Includes all tasks and categories in configuration backup
- **Import**: Restores tasks and categories from backup

### Data Storage
- **Location**: `~/.devbuddy/tasks/`
- **Categories**: `~/.devbuddy/tasks/index.yml`
- **Task Files**: `~/.devbuddy/tasks/categories/{categoryId}.yml`
- **Backup**: Included in main configuration export

### Data Structure
```yaml
# Category Structure (index.yml)
- id: general
  name: General
  description: General and miscellaneous tasks
  color: "#3B82F6"
  icon: "📋"
  createdAt: "2024-01-01T00:00:00.000Z"
  updatedAt: "2024-01-01T00:00:00.000Z"

# Task Structure (categories/{categoryId}.yml)
- id: "task-1234567890"
  title: "Example Task"
  description: "Task description"
  completed: false
  priority: "medium"
  category: "general"
  dueDate: "2024-01-15"
  createdAt: "2024-01-01T00:00:00.000Z"
  updatedAt: "2024-01-01T00:00:00.000Z"
  tags: ["work", "important"]
```

## Keyboard Shortcuts

While in the Tasks section:
- **Enter**: Create new task (when focus is on search bar)
- **Escape**: Close modals
- **Tab**: Navigate between form fields
- **Cmd/Ctrl+K**: Open the Command Palette (fuzzy finder) to navigate and search quickly

## Tips and Best Practices

### Organization
- Use categories to group related tasks
- Set appropriate priorities to focus on important items
- Use tags for cross-category organization
- Set realistic due dates

### Productivity
- Regularly review and update task status
- Use the filtering system to focus on specific task types
- Monitor completion rates in the statistics dashboard
- Leverage the search function for quick task finding

### Category Management
- Create meaningful category names
- Use distinct colors and icons for easy identification
- Keep category descriptions concise but informative
- Regularly review and clean up unused categories

## Troubleshooting

### Common Issues

**Can't create category with duplicate name**
- The system prevents duplicate category names (case-insensitive)
- Choose a different name or edit the existing category

**Tasks not appearing**
- Check if filters are active
- Verify the task category exists
- Try refreshing the tasks list

**Category not showing in filters**
- Ensure the category has been saved properly
- Check if the category has any associated tasks
- Try refreshing the page

### Data Recovery
- Tasks and categories are backed up with configuration export
- Use the import function to restore from backup
- Check `~/.devbuddy/tasks/` directory for data files

## Integration

The Tasks feature integrates seamlessly with other DevBuddy features:
- **Configuration Management**: Included in export/import
- **Theme Support**: Adapts to light/dark themes
- **Responsive Design**: Works on different screen sizes
- **Performance**: Optimized for large task lists
 - **Command Palette (Fuzzy Finder)**: Open with Cmd/Ctrl+K to quickly navigate or search tasks and actions
 - **Pomodoro**: Combine work sessions with tasks for focused execution
