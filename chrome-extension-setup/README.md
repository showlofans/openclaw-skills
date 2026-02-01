# OpenClaw Chrome Extension Setup

This skill provides instructions for configuring OpenClaw's Chrome extension relay functionality in WSL environments, allowing your AI assistant to control the browser for web automation tasks.

## Prerequisites

- OpenClaw installed and running
- Chrome browser installed on Windows system
- Running in WSL environment (or other scenario requiring remote browser control)

## Installation Steps

### 1. Configure Browser Path

```bash
openclaw config set browser.executablePath "/mnt/c/Program Files/Google/Chrome/Application/chrome.exe"
openclaw config set browser.enabled true
```

### 2. Copy Chrome Extension to Windows-Accesible Path

```bash
cp -r ~/.openclaw/browser/chrome-extension /mnt/e/openclaw-workspace/openclaw-chrome-extension
```

### 3. Install Chrome Extension

1. Open Windows Chrome browser
2. Navigate to `chrome://extensions`
3. Enable "Developer Mode"
4. Click "Load unpacked"
5. Select the path: `E:\openclaw-workspace\openclaw-chrome-extension`

### 4. Restart OpenClaw Gateway

```bash
openclaw gateway restart
```

### 5. Verify Configuration

```bash
browser action=status
```

### 6. Use Browser Functionality

- Open any webpage in Chrome
- Click the OpenClaw extension icon in the address bar to connect the tab
- Use browser tools in OpenClaw, for example:
```bash
browser action=snapshot profile=chrome
browser action=open targetUrl=https://www.example.com profile=chrome
```

## Notes

- Extension files must be copied to a Windows-accessible location
- Before using browser functionality, you must connect the extension
- Ensure Chrome browser remains running

## Troubleshooting

- If you get "no tab is connected", ensure you've clicked the extension icon to connect a tab
- If the extension path is not found, use `openclaw browser extension path` command to confirm location
- If browser won't start, check that the path configuration is correct

## Related Files

- Original extension path: `~/.openclaw/browser/chrome-extension`
- Copied path: `E:\openclaw-workspace\openclaw-chrome-extension`
- Configuration file: `~/.openclaw/openclaw.json`