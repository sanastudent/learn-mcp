# Step 00 notes: Are You Ready? Readiness Check

## Tool versions

Checked with Claude in my Claude project:

| Tool | Version |
| --- | --- |
| Node.js | v24.22.3 |
| npm | 11.19.1 |
| Git | 2.55.0.windows.5 |
| Cloudflare CLI (`npx cf --version`) | 1.2.0 |

Node.js is v24.22.1 or later, as required by this step.

## Skills on my Claude account

| Skill | Self-test result |
| --- | --- |
| work-checker | 38/38 passed |
| practice-questions | 29/29 passed |

Both self-tests were run in Claude's sandbox.

## The seven checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | Pending final commit, tag and push. My fork, origin remote and clean working tree were verified. | Repository Git instructions and Git status. |
| 2. The terminal | Yes. Verified Node.js, npm, Git and Cloudflare CLI versions. Set `STOCKROOM_ENV=dev` and read it in the same PowerShell session. Opened a new PowerShell session and confirmed the variable was blank there. | Terminal and environment-variable instructions. |
| 3. Reading TypeScript | Yes. All three predictions were correct. | TypeScript exercise. |
| 4. HTTP, JSON and APIs | Yes. GitHub API returned `HTTP 200 OK`, JSON content type, and `default_branch: main`. | GitHub API response using `curl.exe`. |
| 5. SQL basics | Yes. My predicted result was `Karachi Foods \| 500`. | SQL exercise. |
| 6. Keeping secrets safe | Yes. Identified `.dev.vars` for local secrets, the documented Cloudflare CLI method for production secrets, and the need to rotate or revoke an exposed key first. Verified the relevant `.gitignore` rules. | `.gitignore` and secrets instructions. |
| 7. Working with Claude in a Claude project | Yes. Verified the installed `build-mcp-server` skill, which recommended remote Streamable HTTP for an MCP server accessible to Claude and ChatGPT over the internet. Audited local folder access, available tools and integrations without making changes. GitHub Desktop showed no unexpected commits or changes. | Installed `build-mcp-server` skill and project access/permissions audit. |

## Reflection

- **What I learned:** I learned how to check my development environment, use GitHub, understand basic TypeScript, HTTP, JSON and SQL, and keep API secrets safe. I also learned that an MCP server should use remote HTTP when it needs to be accessible over the internet.

- **What was hard, and how I got past it:** Setting up the tools, understanding environment variables, and troubleshooting Claude skills were challenging. I got past these problems by checking outputs carefully, following instructions step by step, and verifying results instead of guessing.

- **What I will learn next on my own:** I will learn how to build, test and deploy MCP servers, connect them to databases, and understand how MCP tools work in real projects.