<p align="center">
  <a href="https://www.agent200.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/agent200-logo-dark.png">
      <img src="assets/agent200-logo.png" alt="Agent200" width="260">
    </picture>
  </a>
</p>

<h2 align="center">Hi, we're the Agent200 Team 👋</h2>

<p align="center">
  This is the account of the team behind <a href="https://www.agent200.com">Agent200</a>.<br>
  We build and maintain Agent200's open-source SDKs, so developers can give their AI agents the <a href="https://www.agent200.com/connectors/">apps they need</a>.
</p>

<p align="center">
  <a href="https://www.agent200.com"><img src="https://img.shields.io/badge/Website-agent200.com-0b7a47?style=for-the-badge" alt="Website"></a>
  <a href="https://docs.agent200.com"><img src="https://img.shields.io/badge/Docs-docs.agent200.com-0b7a47?style=for-the-badge" alt="Docs"></a>
  <a href="https://github.com/agent200ai"><img src="https://img.shields.io/badge/GitHub-agent200ai-181717?style=for-the-badge&logo=github" alt="GitHub organization"></a>
  <a href="https://github.com/agent200ai/agent200-node"><img src="https://img.shields.io/badge/Node.js_SDK-agent200--node-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js SDK"></a>
  <a href="https://www.npmjs.com/package/@agent200/core"><img src="https://img.shields.io/badge/npm-@agent200/core-cb3837?style=for-the-badge&logo=npm" alt="npm"></a>
</p>

---

### Stop wiring loops. Start shipping agents.

Agent200 runs your agentic loops, executes tools, connects apps, and handles user authentication. You bring the intelligence. We handle the execution.

One SDK and one API key give your agents **[Gmail, Google Calendar, Slack, Notion and more](https://www.agent200.com/connectors/)**.

- **Your users connect their own accounts.** The agent shares a Connect Link, the user signs in once, and Agent200 keeps the connection on its servers.
- **Run the agent on Agent200, or in your own framework.** Call `Agent200.run()` for a result in one call, or give the tools to the OpenAI Agents SDK or the Claude Agent SDK.
- **Decide what the agent may do.** Presets limit the apps and actions it can use, e.g. read only.

### Start building

```bash
npm install @agent200/core
```

```js
import { Agent200 } from '@agent200/core';

const result = await Agent200.run({
    user: 'user_123',
    model: 'openai/gpt-6.2-sol',
    input: 'What is on my calendar today?',
});
```

| | |
|---|---|
| 📦 **Node.js SDK** | [agent200ai/agent200-node](https://github.com/agent200ai/agent200-node): the code, the docs and the examples |
| 📖 **Docs** | [docs.agent200.com](https://docs.agent200.com): guides, concepts and the API reference |
| 🔑 **API key** | Create one in the [Agent200 Playground](https://agent200.com/platform/apikeys/) |
| 🧪 **Examples** | [Runnable examples](https://github.com/agent200ai/agent200-node/tree/main/examples) for `Agent200.run()`, the OpenAI Agents SDK and the Claude Agent SDK |
| 🔌 **Connectors** | [Every app your agents can use](https://www.agent200.com/connectors/) |
| 🌐 **Website** | [www.agent200.com](https://www.agent200.com) |

### Get in touch

Found a bug or have an idea? [Open an issue](https://github.com/agent200ai/agent200-node/issues) in the SDK's repository.
For anything else, write to us at [dev@agent200.com](mailto:dev@agent200.com).

<sub>This is the Agent200 team's account. The company and all its projects live in the <a href="https://github.com/agent200ai">agent200ai</a> organization.</sub>
