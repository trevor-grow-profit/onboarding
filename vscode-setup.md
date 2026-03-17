# VS Code Onboarding Checklist

## 1. Install VS Code
- [ ] Download and install [Visual Studio Code](https://code.visualstudio.com/)

## 2. Install the Claude Code Extension
- [ ] Open VS Code
- [ ] Go to Extensions (`Cmd+Shift+X`)
- [ ] Search for **Claude Code** by Anthropic and install it
- [ ] Sign in with your Anthropic account when prompted

## 3. Clone the Team Repositories
- [ ] Clone the relevant repos into `~/Documents/Github/`
- [ ] Ask your manager which repos you need access to

## 4. Set Up Google Drive MCP
This connects Claude to our shared Google Drive so you can work with docs, sheets, and folders directly.

### 4a. Get OAuth Credentials
- [ ] Ask your manager for the `gcp-oauth.keys.json` credentials file
- [ ] Create the config directory:
  ```bash
  mkdir -p ~/.config/google-drive-mcp
  ```
- [ ] Place the credentials file at:
  ```
  ~/.config/google-drive-mcp/gcp-oauth.keys.json
  ```

### 4b. Authenticate
- [ ] Run the auth flow (this will open a browser window):
  ```bash
  npx @piotr-agier/google-drive-mcp auth
  ```
- [ ] Sign in with your Google account and grant the requested permissions
- [ ] You should see a **"Success"** message in the terminal

### 4c. Register the MCP Server
- [ ] Run the following command to add the server globally:
  ```bash
  ~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude mcp add --scope user gdrive -- npx -y @piotr-agier/google-drive-mcp
  ```
- [ ] Verify it connected:
  ```bash
  ~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude mcp list
  ```
  You should see `gdrive: ... ✓ Connected`

### 4d. Reload VS Code
- [ ] Open the command palette (`Cmd+Shift+P`) and run `Developer: Reload Window`
- [ ] Test it by asking Claude: *"Search for [a folder name] in Google Drive"*

> **Note:** You will only see files and folders that your Google account has been granted access to. Contact your manager to be added to the shared drive.

## 5. Set Up GoHighLevel MCP
- [ ] Ask your manager for the GHL API key and Location ID
- [ ] Run:
  ```bash
  ~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude mcp add --scope user ghl \
    -e GHL_API_KEY=<your-api-key> \
    -e GHL_LOCATION_ID=<your-location-id> \
    -- node ~/Documents/Github/fulfillment/internal-tools/ghl-mcp/build/index.js
  ```
- [ ] Reload VS Code window and verify with `mcp list`
