<p align="center">
  <a href="https://www.agent200.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="agent200-logo-dark.png">
      <img src="agent200-logo.png" alt="Agent200" width="320">
    </picture>
  </a>
</p>

<h3 align="center">Build the agent. Access everything it needs.</h3>

<p align="center">
  <a href="https://www.agent200.com">Website</a> ·
  <a href="https://github.com/agent200ai">GitHub organization</a> ·
  <a href="mailto:dev@agent200.com">dev@agent200.com</a>
</p>

---

[Agent200](https://www.agent200.com) gives AI agents tools and integrations, such as Gmail, Google Calendar, Slack and Notion. One SDK and one API key cover apps, tools, authentication and execution. Each end user of your app connects their own accounts, and Agent200 keeps the OAuth connections on its servers.

### Node.js SDK

| Package | What it does |
|---|---|
| [`@agent200/core`](https://www.npmjs.com/package/@agent200/core) | `Agent200.run()` runs an agent on Agent200. `AgentContext` gives the tools to your own agent framework. |
| [`@agent200/openai-agents`](https://www.npmjs.com/package/@agent200/openai-agents) | Agent200 tools for the OpenAI Agents SDK. |
| [`@agent200/claude-agents`](https://www.npmjs.com/package/@agent200/claude-agents) | Agent200 tools for the Claude Agent SDK. |

```bash
npm install @agent200/core
```

```js
import { Agent200 } from '@agent200/core';

const result = await Agent200.run({
    user: 'user_123',
    input: 'List my latest Notion pages.',
});
```
