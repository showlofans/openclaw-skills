# OpenClaw Feishu Plugin Setup

This skill provides instructions for installing and configuring the OpenClaw Feishu plugin, enabling your AI assistant to receive and respond to messages via Feishu.

## Prerequisites

- OpenClaw installed and running
- Feishu app credentials (App ID and App Secret)

## Installation Steps

### 1. Install the Feishu Plugin

```bash
npm install -g @m1heng-clawd/feishu
```

### 2. Configure Feishu Parameters

```bash
openclaw config set channels.feishu.appId "YOUR_APP_ID_HERE"
openclaw config set channels.feishu.appSecret "YOUR_APP_SECRET_HERE"
openclaw config set channels.feishu.enabled true
```

### 3. Resolve Dependencies (if needed)

```bash
npm install @sinclair/typebox
```

### 4. Restart OpenClaw Gateway

```bash
openclaw gateway restart
```

### 5. Verify Configuration

- Send a message to your bot through Feishu
- Confirm that the bot responds appropriately

## Notes

- Ensure your App ID and App Secret are entered correctly
- If encountering dependency issues, install the missing packages
- The gateway must be restarted for configuration changes to take effect

## Troubleshooting

- If the plugin doesn't load, check that it's installed correctly
- If you can't receive messages, verify network connectivity and firewall settings
- Ensure Feishu app permissions are set correctly

## Related Files

- Plugin path: `~/.openclaw/extensions/feishu/`
- Configuration file: `~/.openclaw/openclaw.json`