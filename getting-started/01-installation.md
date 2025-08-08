# 01. Installation Guide

## Prerequisites

Before installing DevBuddy, ensure you have the following installed:

- **Node.js** (v16 or higher)
- **npm** (comes with Node.js)
- **Git** (for cloning the repository)

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/user-cube/devbuddy
cd devbuddy
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run the Application

#### Development Mode
```bash
npm run dev
```

#### Production Mode
```bash
npm start
```

## First Run

On first run, DevBuddy will:

1. **Create configuration directory** at `~/.devbuddy/`
2. **Redirect to configuration page** for initial setup
3. **Guide you through** setting up integrations and preferences

## Available Scripts

| Script | Description |
|--------|-------------|
| `npm start` | Run the app in production mode |
| `npm run dev` | Run the app in development mode with hot reload |
| `npm run dev:renderer` | Run only the React dev server |
| `npm run build` | Build the app for distribution |
| `npm run build:renderer` | Build only the React app |
| `npm run dist` | Create distributable packages |
| `npm run preview` | Preview the built React app |

## Building for Distribution

To create distributable packages:

```bash
npm run dist
```

This will create platform-specific packages in the `dist/` directory.

### Icon Generation

Generate app icons for all platforms:

```bash
python scripts/generate-icons-python.py
```

This creates icons for:
- **macOS**: `.icns` files with @2x support
- **Windows**: `.ico` files
- **Linux**: PNG icons in various sizes
- **Electron**: Generic PNG icons

## Troubleshooting

### Common Issues

#### Port Already in Use
If you get a port conflict error:
```bash
# Check what's using the port
lsof -i :10000

# Kill the process or change the port in configuration
```

#### Permission Issues
If you encounter permission issues:
```bash
# On macOS/Linux
sudo chown -R $(whoami) ~/.devbuddy/

# On Windows (run as Administrator)
```

#### Node.js Version Issues
Ensure you're using Node.js v16 or higher:
```bash
node --version
npm --version
```

### Getting Help

If you encounter issues:

1. Check the [Configuration Guide](configuration/Configuration.md)
2. Review the [Development Guide](development/Development-Guide.md)
3. Check the application logs in `~/.devbuddy/logs/`
4. Open an issue on the project repository

## Next Steps

After installation:

1. [First Run Setup](getting-started/First-Run-Setup.md) - Configure your integrations
2. [Configuration Guide](configuration/Configuration.md) - Learn about all settings
3. [Local Redirects](features/Redirects.md) - Set up custom domain redirects
4. [Repository Management](features/Repositories.md) - Configure local repository scanning
