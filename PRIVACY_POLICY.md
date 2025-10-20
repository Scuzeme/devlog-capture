# Privacy Policy for DevLog Capture

**Last Updated:** October 2025

## Overview

DevLog Capture is a browser extension designed to help users capture console logs and network activity for debugging purposes. This privacy policy explains how the extension handles data.

## Data Collection

DevLog Capture collects the following data **locally on your device only**:

1. **Console Logs**: All console messages (log, warn, error, info, debug) from websites you visit
2. **Network Requests**: URLs, request methods, response codes, headers, and timing information
3. **JavaScript Errors**: Uncaught errors and unhandled promise rejections
4. **Timestamps**: When each log entry or network request occurred
5. **Tab Information**: Which browser tab generated the logs

## Data Storage

- **All data is stored IN-MEMORY only** on your local device
- **No data is stored persistently** (no hard drive, no database)
- **Data is automatically deleted after 30 minutes**
- **All data is deleted when you close your browser**
- **No cloud storage or remote servers are used**

## Data Transmission

**DevLog Capture NEVER transmits any data to external servers.**

- No data is sent to the extension developer
- No data is sent to third-party services
- No analytics or tracking is performed
- No telemetry is collected
- The extension works completely offline

## Data Export

- Data is only saved to your computer when YOU explicitly click "Export Logs"
- Exported files are saved to your Downloads folder
- YOU control who has access to exported files
- YOU decide if and when to share exported logs with anyone

## Permissions Explained

The extension requires the following permissions:

### `webRequest`
**Purpose:** Monitor network activity to capture request/response information
**Data Access:** URLs, methods, headers, status codes
**Usage:** Only for logging; never modified or transmitted

### `storage`
**Purpose:** Temporarily store captured logs in browser memory
**Data Access:** Console logs and network data
**Usage:** In-memory storage only; auto-deleted after 30 minutes

### `downloads`
**Purpose:** Save exported log files to your Downloads folder
**Data Access:** File system write access to Downloads folder only
**Usage:** Only when you click "Export Logs"

### `scripting`
**Purpose:** Inject code to capture console messages
**Data Access:** Ability to run scripts on web pages
**Usage:** Only to intercept console.log/warn/error calls

### `debugger`
**Purpose:** Capture console logs from all contexts (including CSP-restricted sites)
**Data Access:** Full debugging access to tabs
**Usage:** Only for capturing console messages; never modifies page behavior

### `tabs`
**Purpose:** Know which tab generated which logs
**Data Access:** Tab IDs and basic tab information
**Usage:** Organizing logs by source tab

### `<all_urls>` (Host Permissions)
**Purpose:** Capture logs from any website you visit
**Data Access:** Access to all websites
**Usage:** Passive monitoring only; never modifies content

## Third-Party Services

DevLog Capture does NOT use any third-party services, including:
- No analytics services (Google Analytics, etc.)
- No crash reporting services
- No advertising networks
- No social media integrations
- No external APIs

## User Rights

You have the right to:

1. **View your data**: Open the extension popup to see statistics
2. **Export your data**: Click "Export Logs" to save data to your computer
3. **Delete your data**: Close browser or wait 30 minutes for auto-deletion
4. **Disable the extension**: Turn off or uninstall at any time
5. **Inspect the code**: All source code is visible in the extension files

## Children's Privacy

DevLog Capture does not knowingly collect data from children under 13. The extension is designed for developers and technical users.

## Changes to This Policy

If this privacy policy changes, the "Last Updated" date will be updated. Changes will be reflected in the extension listing on the Chrome Web Store.

## Open Source

DevLog Capture is transparent about its operations:
- All code is visible in the extension files
- You can audit what the extension does
- No obfuscated or minified code (except browser libraries)

## Contact

For privacy concerns or questions about data handling, please contact the developer through the Chrome Web Store support page.

## Compliance

This extension complies with:
- Chrome Web Store Developer Program Policies
- General Data Protection Regulation (GDPR) principles
- California Consumer Privacy Act (CCPA) principles

## Data Retention Summary

| Data Type | Storage Location | Duration | Transmission |
|-----------|------------------|----------|--------------|
| Console Logs | Browser Memory | 30 minutes | Never |
| Network Logs | Browser Memory | 30 minutes | Never |
| Exported Files | Your Computer | Until you delete | Your choice |

## Your Consent

By installing DevLog Capture, you consent to this privacy policy. If you do not agree, please do not install or use the extension.

---

**Remember:** All data stays on YOUR device. You are in complete control.
