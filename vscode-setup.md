# VS Code Onboarding Checklist

## 1. Install VS Code
- [ ] Download and install [Visual Studio Code](https://code.visualstudio.com/)

## 2. Install the Claude Code Extension
- [ ] Open VS Code
- [ ] Go to Extensions (`Cmd+Shift+X`)
- [ ] Search for **Claude Code** by Anthropic and install it
- [ ] Sign in with your Anthropic account when prompted

## 3. Clone the Team Repositories
- [ ] Install GitHub CLI if you don't have it: `brew install gh`
- [ ] Authenticate: `gh auth login`
- [ ] Create the repos directory: `mkdir -p ~/Documents/Github`
- [ ] Clone the repos you need (ask your manager which apply to your role):
  ```bash
  cd ~/Documents/Github
  gh repo clone Grow-Profit-Ads/fulfillment
  gh repo clone Grow-Profit-Ads/operations
  gh repo clone Grow-Profit-Ads/sales
  gh repo clone Grow-Profit-Ads/team
  gh repo clone Grow-Profit-Ads/our-marketing
  gh repo clone Grow-Profit-Ads/onboarding
  ```

---

## MCP Setup

MCPs connect Claude directly to our tools. Run each setup command in your terminal.

> **Tip:** After adding all MCPs, run this once to verify everything connected:
> ```bash
> ~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude mcp list
> ```
> Then reload VS Code: `Cmd+Shift+P` → `Developer: Reload Window`

---

## 4. Google Drive MCP
Connects Claude to our shared Google Drive (docs, sheets, folders).

> Each person authenticates with their own Google account. You'll only see files your account has access to — ask your manager to add you to the shared drive if needed.

### 4a. Get the credentials file
- [ ] Ask your manager for the `gcp-oauth.keys.json` file
- [ ] Save it to:
  ```
  ~/.config/google-drive-mcp/gcp-oauth.keys.json
  ```
  (create the folder if it doesn't exist: `mkdir -p ~/.config/google-drive-mcp`)

### 4b. Authenticate with your Google account
- [ ] Run (this will open a browser window):
  ```bash
  npx @piotr-agier/google-drive-mcp auth
  ```
- [ ] Sign in with your **Grow Profit Google account** and grant permissions
- [ ] You should see a **Success** message in the terminal

### 4c. Register the MCP server
- [ ] Run:
  ```bash
  ~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude mcp add --scope user gdrive -- npx -y @piotr-agier/google-drive-mcp
  ```

---

## 5. Slack MCP
Connects Claude to our Slack workspace so it can read channels and send messages.

> Everyone uses the same bot token — ask your manager for it.

- [ ] Run (replace `<token>` with the token your manager gives you):
  ```bash
  ~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude mcp add --scope user slack \
    -e SLACK_MCP_XOXB_TOKEN=<token> \
    -e SLACK_MCP_ADD_MESSAGE_TOOL=true \
    -- /opt/homebrew/bin/node /opt/homebrew/lib/node_modules/slack-mcp-server/bin/index.js
  ```
  > Note: Install the server first if needed: `npm install -g slack-mcp-server`

---

## 6. GoHighLevel MCP
Connects Claude to our GHL CRM.

> Everyone uses the same API key — ask your manager for it.

- [ ] Run (replace the placeholders with credentials from your manager):
  ```bash
  ~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude mcp add --scope user ghl \
    -e GHL_API_KEY=<api-key> \
    -e GHL_LOCATION_ID=<location-id> \
    -- /opt/homebrew/bin/node ~/Documents/Github/fulfillment/internal-tools/ghl-mcp/build/index.js
  ```

---

## 7. GitHub MCP
Connects Claude to our GitHub org so it can read/write issues, PRs, and code.

> Each person needs their own GitHub Personal Access Token.

### 7a. Generate a token
- [ ] Go to **GitHub → Settings → Developer Settings → Personal Access Tokens → Fine-grained tokens**
- [ ] Click **Generate new token**
- [ ] Set **Resource owner** to **Grow-Profit-Ads**
- [ ] Set **Repository access** to **All repositories**
- [ ] Under **Permissions**, enable:
  - Issues → Read & Write
  - Pull requests → Read & Write
  - Contents → Read & Write
  - Metadata → Read (required)
- [ ] Copy the token (starts with `github_pat_`)

### 7b. Register the MCP server
- [ ] Run (replace `<token>` with your token):
  ```bash
  npm install -g @modelcontextprotocol/server-github

  ~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude mcp add --scope user github \
    -e GITHUB_PERSONAL_ACCESS_TOKEN=<token> \
    -- /opt/homebrew/bin/node /opt/homebrew/lib/node_modules/@modelcontextprotocol/server-github/dist/index.js
  ```

---

## 8. OpenAI MCP
Connects Claude to OpenAI — includes DALL-E 3 image generation and 200+ other tools.

> Everyone uses the same API key — ask your manager for it.

- [ ] Run (replace `<api-key>` with the key from your manager):
  ```bash
  npm install -g @robinson_ai_systems/openai-mcp

  ~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude mcp add --scope user openai \
    -e OPENAI_API_KEY=<api-key> \
    -- /opt/homebrew/bin/node /opt/homebrew/lib/node_modules/@robinson_ai_systems/openai-mcp/build/index.js
  ```

---

## 9. Ideogram MCP
Connects Claude to Ideogram V2 for ad creatives with text and logos. This is a custom wrapper — not an npm package.

> Ask your manager for the API key and to copy the server files to your machine.

### 9a. Get the server files
- [ ] Ask your manager to copy `~/.config/ideogram-mcp/` to your machine (contains `index.js` and `package.json`)
- [ ] Install dependencies:
  ```bash
  cd ~/.config/ideogram-mcp && npm install
  ```

### 9b. Register the MCP server
- [ ] Run (replace `<api-key>` with the Ideogram key from your manager):
  ```bash
  ~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude mcp add --scope user ideogram \
    -e IDEOGRAM_API_KEY=<api-key> \
    -- /opt/homebrew/bin/node /Users/$USER/.config/ideogram-mcp/index.js
  ```

---

## 10. Replicate MCP
Connects Claude to Replicate for photorealistic image generation with Flux.

> Everyone uses the same API token — ask your manager for it.

- [ ] Run (replace `<token>` with the token from your manager):
  ```bash
  npm install -g replicate-mcp

  ~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude mcp add --scope user replicate \
    -e REPLICATE_API_TOKEN=<token> \
    -- /opt/homebrew/bin/node /opt/homebrew/lib/node_modules/replicate-mcp/dist/index.js
  ```

---

## 11. Final Verification
- [ ] Run `~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude mcp list` — all 7 servers should show `✓ Connected`
- [ ] Reload VS Code: `Cmd+Shift+P` → `Developer: Reload Window`
- [ ] Test each connection by asking Claude:
  - *"Search for [folder name] in Google Drive"*
  - *"Show me the last 5 messages in #general on Slack"*
  - *"List repos in Grow-Profit-Ads on GitHub"*
  - *"Look up [contact name] in GHL"*
  - *"Generate an image of a mountain at sunset"* (tests DALL-E via OpenAI MCP)
