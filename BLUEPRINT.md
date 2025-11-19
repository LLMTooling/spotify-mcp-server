Here is a comprehensive, architectural blueprint for building a Spotify MCP server. This is designed for a "one-shot" implementation, meaning you can follow these steps linearly to get a fully functional server.

### **Project Overview**
*   **Language:** TypeScript (Node.js)
*   **Protocol:** Model Context Protocol (MCP) via `@modelcontextprotocol/sdk`
*   **Architecture:**
    *   **Auth Service:** A standalone script to perform the initial OAuth Handshake and save tokens locally.
    *   **API Handler:** An Axios instance with interceptors to handle automatic token refreshing.
    *   **MCP Server:** Exposes Spotify API endpoints as executable Tools for the LLM.

---

### **Phase 1: Project Initialization & Quality Control**

#### 1. File Structure
Create the following directory structure:
```text
spotify-mcp/
├── src/
│   ├── auth/
│   │   ├── setup.ts       <-- Initial auth script
│   │   └── token-manager.ts <-- Handles reading/writing/refreshing tokens
│   ├── tools/
│   │   └── spotify-api.ts <-- Maps MCP tools to Spotify Endpoints
│   └── index.ts           <-- Main Entry point
├── package.json
├── tsconfig.json
├── eslint.config.mjs
└── .env
```

#### 2. `package.json` (Dependencies)
```json
{
  "name": "spotify-mcp-server",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "auth": "tsx src/auth/setup.ts",
    "lint": "eslint src/**/*.ts"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.1",
    "axios": "^1.7.0",
    "dotenv": "^16.4.5",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@eslint/js": "^9.0.0",
    "@types/node": "^20.0.0",
    "eslint": "^9.0.0",
    "globals": "^15.0.0",
    "tsx": "^4.7.0",
    "typescript": "^5.4.0",
    "typescript-eslint": "^8.0.0",
    "open": "^10.1.0",
    "express": "^4.19.0",
    "@types/express": "^4.17.0"
  }
}
```

#### 3. `tsconfig.json` (Strict Typing)
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"]
}
```

#### 4. `eslint.config.mjs` (Modern Flat Config)
```javascript
import globals from "globals";
import pluginJs from "@eslint/js";
import tseslint from "typescript-eslint";

export default [
  { files: ["**/*.ts"] },
  { languageOptions: { globals: globals.node } },
  pluginJs.configs.recommended,
  ...tseslint.configs.recommended,
  {
    rules: {
      "@typescript-eslint/no-unused-vars": "warn",
      "@typescript-eslint/no-explicit-any": "warn",
      "no-console": ["warn", { allow: ["error", "info"] }]
    }
  }
];
```

---

### **Phase 2: Authentication Infrastructure**

We need a way to get tokens initially and a way to keep them alive.

#### 1. `.env` Setup
Create a `.env` file. You must get these from the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).
```ini
SPOTIFY_CLIENT_ID=your_client_id_here
SPOTIFY_CLIENT_SECRET=your_client_secret_here
SPOTIFY_REDIRECT_URI=http://localhost:8888/callback
```

#### 2. `src/auth/token-manager.ts`
This handles storage and automatic refreshing.

```typescript
import fs from 'fs/promises';
import path from 'path';
import axios from 'axios';
import dotenv from 'dotenv';

dotenv.config();

const TOKEN_PATH = path.join(process.cwd(), 'spotify-tokens.json');

interface TokenData {
  access_token: string;
  refresh_token: string;
  expires_at: number;
}

export class TokenManager {
  private tokenData: TokenData | null = null;

  async loadTokens(): Promise<TokenData | null> {
    try {
      const data = await fs.readFile(TOKEN_PATH, 'utf-8');
      this.tokenData = JSON.parse(data);
      return this.tokenData;
    } catch (error) {
      return null;
    }
  }

  async saveTokens(data: any) {
    const tokens: TokenData = {
      access_token: data.access_token,
      refresh_token: data.refresh_token || this.tokenData?.refresh_token,
      // Calculate expiry (current time + expires_in seconds - buffer)
      expires_at: Date.now() + (data.expires_in * 1000)
    };
    
    this.tokenData = tokens;
    await fs.writeFile(TOKEN_PATH, JSON.stringify(tokens, null, 2));
  }

  async getValidAccessToken(): Promise<string> {
    if (!this.tokenData) await this.loadTokens();
    if (!this.tokenData) throw new Error("No tokens found. Run 'npm run auth' first.");

    // Check if expired (with 1 minute buffer)
    if (Date.now() > this.tokenData.expires_at - 60000) {
      await this.refreshAccessToken();
    }

    return this.tokenData.access_token;
  }

  private async refreshAccessToken() {
    console.error("Refreshing Spotify Access Token...");
    try {
      const params = new URLSearchParams();
      params.append('grant_type', 'refresh_token');
      params.append('refresh_token', this.tokenData!.refresh_token);

      const authHeader = Buffer.from(
        `${process.env.SPOTIFY_CLIENT_ID}:${process.env.SPOTIFY_CLIENT_SECRET}`
      ).toString('base64');

      const response = await axios.post('https://accounts.spotify.com/api/token', params, {
        headers: {
          'Content-Type': 'application/x-www-form-urlencoded',
          'Authorization': `Basic ${authHeader}`
        }
      });

      await this.saveTokens(response.data);
    } catch (error) {
      console.error("Failed to refresh token. You may need to re-authenticate.");
      throw error;
    }
  }
}

export const tokenManager = new TokenManager();
```

#### 3. `src/auth/setup.ts` (The "One-Time" Script)
Run this script (`npm run auth`) to log in via the browser.

```typescript
import express from 'express';
import open from 'open';
import dotenv from 'dotenv';
import axios from 'axios';
import { tokenManager } from './token-manager.js';

dotenv.config();

const app = express();
const port = 8888;

const SCOPES = [
  'user-read-playback-state',
  'user-modify-playback-state',
  'user-read-currently-playing'
].join(' ');

app.get('/login', (req, res) => {
  const params = new URLSearchParams({
    response_type: 'code',
    client_id: process.env.SPOTIFY_CLIENT_ID!,
    scope: SCOPES,
    redirect_uri: process.env.SPOTIFY_REDIRECT_URI!,
  });
  res.redirect(`https://accounts.spotify.com/authorize?${params.toString()}`);
});

app.get('/callback', async (req, res) => {
  const code = req.query.code as string;
  if (!code) {
    res.send('No code provided');
    return;
  }

  try {
    const params = new URLSearchParams();
    params.append('code', code);
    params.append('redirect_uri', process.env.SPOTIFY_REDIRECT_URI!);
    params.append('grant_type', 'authorization_code');

    const authHeader = Buffer.from(
      `${process.env.SPOTIFY_CLIENT_ID}:${process.env.SPOTIFY_CLIENT_SECRET}`
    ).toString('base64');

    const response = await axios.post('https://accounts.spotify.com/api/token', params, {
      headers: {
        'Content-Type': 'application/x-www-form-urlencoded',
        'Authorization': `Basic ${authHeader}`
      }
    });

    await tokenManager.saveTokens(response.data);
    res.send('Authentication successful! You can close this window and start the MCP server.');
    process.exit(0);
  } catch (error) {
    console.error(error);
    res.send('Authentication failed check console.');
  }
});

app.listen(port, async () => {
  console.log(`Auth server running on http://localhost:${port}`);
  await open(`http://localhost:${port}/login`);
});
```

---

### **Phase 3: API Implementation**

#### `src/tools/spotify-api.ts`
This file contains the wrapper logic that fetches the token and executes the request.

```typescript
import axios, { AxiosRequestConfig } from 'axios';
import { tokenManager } from '../auth/token-manager.js';

const BASE_URL = 'https://api.spotify.com/v1';

/**
 * Generic helper to make authenticated requests to Spotify
 */
export async function spotifyRequest<T>(
  method: 'GET' | 'POST' | 'PUT',
  endpoint: string,
  data?: any,
  params?: any
): Promise<T | null> {
  const token = await tokenManager.getValidAccessToken();

  const config: AxiosRequestConfig = {
    method,
    url: `${BASE_URL}${endpoint}`,
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json',
    },
    params,
    data
  };

  try {
    const response = await axios(config);
    return response.data;
  } catch (error: any) {
    if (error.response) {
      // Clean error messaging for the LLM
      const status = error.response.status;
      const msg = error.response.data?.error?.message || error.message;
      
      if (status === 403) throw new Error(`Spotify Forbidden: ${msg} (Is user Premium?)`);
      if (status === 404) throw new Error(`Spotify Not Found: ${msg} (Is a device active?)`);
      
      throw new Error(`Spotify API Error ${status}: ${msg}`);
    }
    throw error;
  }
}
```

---

### **Phase 4: The MCP Server (`index.ts`)**

This ties everything together. It defines the tools using Zod schemas and delegates to the `spotifyRequest` helper.

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";
import { spotifyRequest } from "./tools/spotify-api.js";

// Initialize Server
const server = new McpServer({
  name: "spotify-mcp-server",
  version: "1.0.0",
});

// --- 1. Get Playback State ---
server.tool(
  "spotify_get_playback_state",
  "Get information about the user's current playback state, including track, progress, and active device.",
  {
    market: z.string().optional().describe("ISO 3166-1 alpha-2 country code"),
  },
  async ({ market }) => {
    const data = await spotifyRequest("GET", "/me/player", undefined, { market });
    if (!data) return { content: [{ type: "text", text: "No active playback found." }] };
    return { content: [{ type: "text", text: JSON.stringify(data, null, 2) }] };
  }
);

// --- 2. Get Currently Playing Track ---
server.tool(
  "spotify_get_current_track",
  "Get the object currently being played on the user's Spotify account.",
  {
    market: z.string().optional(),
  },
  async ({ market }) => {
    const data = await spotifyRequest("GET", "/me/player/currently-playing", undefined, { market });
    if (!data) return { content: [{ type: "text", text: "Nothing currently playing." }] };
    return { content: [{ type: "text", text: JSON.stringify(data, null, 2) }] };
  }
);

// --- 3. Start/Resume Playback ---
server.tool(
  "spotify_start_resume_playback",
  "Start a new context or resume current playback on the user's active device.",
  {
    device_id: z.string().optional().describe("The id of the device to target."),
    context_uri: z.string().optional().describe("Spotify URI of the context to play (album, artist, playlist)."),
    uris: z.array(z.string()).optional().describe("Array of track URIs to play."),
    position_ms: z.number().optional().describe("Position in ms to start."),
  },
  async ({ device_id, context_uri, uris, position_ms }) => {
    const body: any = {};
    if (context_uri) body.context_uri = context_uri;
    if (uris) body.uris = uris;
    if (position_ms !== undefined) body.position_ms = position_ms;

    await spotifyRequest("PUT", "/me/player/play", body, { device_id });
    return { content: [{ type: "text", text: "Playback started/resumed." }] };
  }
);

// --- 4. Pause Playback ---
server.tool(
  "spotify_pause_playback",
  "Pause playback on the user's account.",
  {
    device_id: z.string().optional(),
  },
  async ({ device_id }) => {
    await spotifyRequest("PUT", "/me/player/pause", undefined, { device_id });
    return { content: [{ type: "text", text: "Playback paused." }] };
  }
);

// --- 5. Skip to Next ---
server.tool(
  "spotify_skip_next",
  "Skips to next track in the user's queue.",
  {
    device_id: z.string().optional(),
  },
  async ({ device_id }) => {
    await spotifyRequest("POST", "/me/player/next", undefined, { device_id });
    return { content: [{ type: "text", text: "Skipped to next track." }] };
  }
);

// --- 6. Skip to Previous ---
server.tool(
  "spotify_skip_previous",
  "Skips to previous track in the user's queue.",
  {
    device_id: z.string().optional(),
  },
  async ({ device_id }) => {
    await spotifyRequest("POST", "/me/player/previous", undefined, { device_id });
    return { content: [{ type: "text", text: "Skipped to previous track." }] };
  }
);

// --- 7. Set Repeat Mode ---
server.tool(
  "spotify_set_repeat_mode",
  "Set the repeat mode for the user's playback.",
  {
    state: z.enum(["track", "context", "off"]).describe("track, context, or off"),
    device_id: z.string().optional(),
  },
  async ({ state, device_id }) => {
    await spotifyRequest("PUT", "/me/player/repeat", undefined, { state, device_id });
    return { content: [{ type: "text", text: `Repeat mode set to ${state}.` }] };
  }
);

// --- 8. Set Volume ---
server.tool(
  "spotify_set_volume",
  "Set the volume for the user's current playback device.",
  {
    volume_percent: z.number().min(0).max(100).describe("Volume 0-100"),
    device_id: z.string().optional(),
  },
  async ({ volume_percent, device_id }) => {
    await spotifyRequest("PUT", "/me/player/volume", undefined, { volume_percent, device_id });
    return { content: [{ type: "text", text: `Volume set to ${volume_percent}%.` }] };
  }
);

// --- 9. Get Queue ---
server.tool(
  "spotify_get_queue",
  "Get the list of objects that make up the user's queue.",
  {},
  async () => {
    const data = await spotifyRequest("GET", "/me/player/queue");
    return { content: [{ type: "text", text: JSON.stringify(data, null, 2) }] };
  }
);

// Start the server
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("Spotify MCP Server running on stdio");
}

main().catch((error) => {
  console.error("Server error:", error);
  process.exit(1);
});
```

---

### **Phase 5: Execution Instructions**

#### 1. Build the Server
```bash
npm install
npm run build
```

#### 2. Authenticate
You must run this once (and occasionally if your refresh token is revoked).
```bash
npm run auth
```
*   This will open your browser.
*   Login to Spotify.
*   Wait for the "Authentication successful" message.
*   This creates `spotify-tokens.json` in your project root.

#### 3. Configure Claude Desktop (or other MCP client)
Add this to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "spotify": {
      "command": "node",
      "args": ["/ABSOLUTE/PATH/TO/spotify-mcp/dist/index.js"],
      "env": {
        "SPOTIFY_CLIENT_ID": "your_client_id",
        "SPOTIFY_CLIENT_SECRET": "your_client_secret"
      }
    }
  }
}
```

#### 4. Usage
Restart Claude. You can now ask:
*   "What song is playing?"
*   "Turn the volume down to 50%"
*   "Queue 'Bohemian Rhapsody'" (Note: You might need to create a `search` tool for this, or use the URIs directly if you know them, but `get_queue` is fully implemented).
*   "Pause the music."
