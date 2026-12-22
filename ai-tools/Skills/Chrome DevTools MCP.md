---
category: "Web quality"
kind: "MCP server"
summary: "Measure page speed in Chrome and investigate bottlenecks."
source: "https://github.com/ChromeDevTools/chrome-devtools-mcp"
---

[[Index|← Skill library]]

check how fast your site really is

- Lets the agent control Chrome and the testing tools web developers use, not just open a page and take a screenshot
- It makes Chrome act like a slower computer and checks whether the main part of the page shows up in about two and a half seconds
- A full report with the numbers your site should hit and how close it got, plus what's slowing it down

## Source

https://github.com/ChromeDevTools/chrome-devtools-mcp

## Install

```
Install this mcp for this project

{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

then follow install

```
npx -y chrome-devtools-mcp@latest
```

 start new session afterwards
## Basic use

```
use the chrome dev tools mcp to analyze the performance of this app and give a report
```