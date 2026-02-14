<div align="center">

<br/>

<img src="./assets/image.png" alt="CodeFlow CLI Logo" width="500" style="border-radius: 20px;"/>

<br/>
<br/>

<h1 style="border: none; margin: 0;">
  ⚡ CodeFlow CLI ⚡
</h1>

<p align="center">
  <a href="https://www.npmjs.com/package/codeflow-cli">
    <img src="https://img.shields.io/npm/v/codeflow-cli.svg?style=for-the-badge&logo=npm&logoColor=white&color=CB3837" alt="npm version"/>
  </a>
  <a href="https://www.npmjs.com/package/codeflow-cli">
    <img src="https://img.shields.io/npm/dm/codeflow-cli.svg?style=for-the-badge&logo=npm&logoColor=white&color=CB3837" alt="npm downloads"/>
  </a>
  <img src="https://img.shields.io/badge/license-MIT-green.svg?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="License"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/node-%3E%3D18-brightgreen.svg?style=for-the-badge&logo=node.js&logoColor=white" alt="Node"/>
  <img src="https://img.shields.io/badge/TypeScript-5.9-blue.svg?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge" alt="PRs Welcome"/>
</p>

<br/>

<h3>
  🎯 <em>Plan Your Flow, Code With Confidence</em> 🎯
</h3>

<p style="font-size: 18px; color: #666;">
  <strong>The Intelligent Planning Layer for AI Coding Agents</strong>
</p>

<p style="font-size: 16px; margin-top: 20px;">
  Transform your ideas into detailed, verifiable implementation plans before writing a single line of code.
</p>

<br/>

<p>
  <a href="#-quick-start"><strong>🚀 Quick Start</strong></a> •
  <a href="#-features"><strong>📖 Documentation</strong></a> •
  <a href="#-usage-examples"><strong>💻 Examples</strong></a> •
  <a href="CONTRIBUTING.md"><strong>🤝 Contributing</strong></a>
</p>

<br/>

---

<br/>

<div align="center">

<img src="./assets/logo.png" alt="CodeFlow CLI Logo" width="500" style="border-radius: 20px;"/>

<br/>
<br/>

</div>

---

## 🌟 **Why CodeFlow?**

> **Stop letting AI jump straight into code!** CodeFlow sits between your intent and AI agents, creating a structured planning layer that ensures quality, consistency, and maintainability.

### ❌ **The Problem**
- AI agents jump to code without proper planning
- Lost context in large codebases
- Hallucinated APIs and misunderstood requirements
- Regressions and unexpected bugs
- Hours of cleanup and refactoring

### ✅ **The CodeFlow Solution**
- 📋 **Detailed Planning** - Break down complex tasks into manageable phases
- 🎯 **Context-Aware** - Understands your project structure
- 🔍 **Verifiable** - Check if implementation matches the plan
- 🤖 **Agent-Agnostic** - Works with Cursor, Claude, Copilot, etc.
- ⚡ **Fast** - Generate plans in seconds with AI

---

## 🎨 **Features**

<table>
<tr>
<td width="33%" align="center">
<h3>🧠 AI-Powered Planning</h3>
<p>Leverage GPT-4 or Claude to generate detailed, phase-based implementation plans</p>
</td>
<td width="33%" align="center">
<h3>📊 Smart Analysis</h3>
<p>Automatically analyzes your codebase structure, dependencies, and patterns</p>
</td>
<td width="33%" align="center">
<h3>✅ Auto Verification</h3>
<p>Compares your implementation against the plan to catch gaps and issues</p>
</td>
</tr>
<tr>
<td width="33%" align="center">
<h3>📤 Multi-Format Export</h3>
<p>Export plans as Markdown, JSON, or agent-specific formats</p>
</td>
<td width="33%" align="center">
<h3>🔄 Phase Management</h3>
<p>Break complex tasks into sequential, manageable phases</p>
</td>
<td width="33%" align="center">
<h3>🎭 Framework Aware</h3>
<p>Understands React, Express, Next.js, and more</p>
</td>
</tr>
</table>

---

## 🚀 **Quick Start**

### 📦 **Installation**

```bash
# Install globally (recommended)
npm install -g codeflow-cli

# Or use with npx
npx codeflow-cli init
```

### 🔑 **Setup API Key**

CodeFlow supports **OpenAI** or **Anthropic**:

```bash
# Option 1: OpenAI (Recommended)
export OPENAI_API_KEY="sk-your-api-key-here"

# Option 2: Anthropic Claude
export ANTHROPIC_API_KEY="sk-ant-your-api-key-here"

# Option 3: Use .env file
echo "OPENAI_API_KEY=sk-..." > .env
```

### ⚡ **3-Step Workflow**

```bash
# 1️⃣ Initialize in your project
codeflow init

# 2️⃣ Generate a plan
codeflow plan "Add user authentication with JWT and bcrypt"

# 3️⃣ Export for your AI agent
codeflow export plan-<id> --format cursor
```

That's it! Now give the exported plan to your AI coding agent.

---

## 📋 **Complete Workflow**

```mermaid
graph LR
    A[💡 Your Idea] --> B[🤖 CodeFlow Analyzes]
    B --> C[📝 Generates Plan]
    C --> D[📤 Export Plan]
    D --> E[🤖 AI Agent Codes]
    E --> F[✅ CodeFlow Verifies]
    F --> G{Pass?}
    G -->|Yes| H[🎉 Done!]
    G -->|No| I[🔄 Iterate]
    I --> C
```

---

## 💻 **Usage Examples**

### **Example 1: Add Authentication**

```bash
# Generate detailed plan
$ codeflow plan "Add JWT authentication with refresh tokens"

✔ Codebase analyzed
✔ Plan generated
✔ Plan saved

╔═══════════════════════════════════════════════════════════╗
║        ✨  Plan Generated Successfully!  ✨            ║
╚═══════════════════════════════════════════════════════════╝

Plan Summary:
  Plan ID: plan-1708123456789
  Phases: 3
  Files Affected: 8
  Complexity: Medium
  Estimated Time: 2-3 hours

Phases:
  1. Setup authentication middleware (4 tasks)
  2. Create auth routes and controllers (5 tasks)
  3. Add token refresh mechanism (3 tasks)

💡 Next: codeflow export plan-1708123456789 --format cursor
```

### **Example 2: Interactive Mode**

```bash
$ codeflow plan --interactive

? What would you like to build? » Add user profile page
? Any specific requirements? » Should include avatar upload and bio editing
? Which files should be modified? » Let CodeFlow decide
? Generate plan now? » Yes

Analyzing... ⠼
```

### **Example 3: Phase-by-Phase Implementation**

```bash
# Export just Phase 1
$ codeflow export plan-123 --phase 1 -o phase1.md

# Implement Phase 1 with your AI agent...

# Verify Phase 1
$ codeflow verify plan-123 --phase 1

✔ Phase 1 verification complete

  ✅ auth.middleware.ts created
  ✅ jwt.utils.ts created
  ⚠️  Missing: Error handling in middleware
  
  2/3 tasks completed (66%)

# Continue with Phase 2...
$ codeflow export plan-123 --phase 2
```

### **Example 4: Verification with Report**

```bash
$ codeflow verify plan-123 --report report.md

✅ Overall Status: PARTIAL

Summary:
  Total Tasks: 12
  Completed: 9 ✓
  Partial: 2 ⚠
  Missing: 1 ✗

📄 Report saved to: report.md
```

---

## 🎯 **Commands Reference**

<details>
<summary><b>📘 codeflow init</b> - Initialize CodeFlow</summary>

```bash
codeflow init [options]

Options:
  -n, --name <name>    Project name
  --skip-analysis      Skip initial codebase analysis

Examples:
  codeflow init
  codeflow init --name "My Awesome Project"
  codeflow init --skip-analysis
```

Creates `.codeflow/` directory with configuration and analyzes your project.

</details>

<details>
<summary><b>📝 codeflow plan</b> - Generate implementation plan</summary>

```bash
codeflow plan [description] [options]

Arguments:
  description          What you want to build

Options:
  -i, --interactive    Interactive mode with prompts
  -o, --output <path>  Save plan to specific path
  -f, --format <fmt>   Output format (markdown, json)

Examples:
  codeflow plan "Add REST API for blog posts"
  codeflow plan --interactive
  codeflow plan "Refactor auth" -o plans/auth-refactor.md
  codeflow plan "Add dark mode" --format json
```

Generates a detailed, phase-based implementation plan using AI.

</details>

<details>
<summary><b>✅ codeflow verify</b> - Verify implementation</summary>

```bash
codeflow verify <plan-id> [options]

Arguments:
  plan-id              ID of the plan to verify

Options:
  -p, --phase <num>    Verify specific phase only
  -t, --task <id>      Verify specific task only
  -r, --report <path>  Save verification report
  --fix                Attempt auto-fix (experimental)

Examples:
  codeflow verify plan-123
  codeflow verify plan-123 --phase 1
  codeflow verify plan-123 --report verification.md
  codeflow verify plan-123 --fix
```

Compares your code against the plan and identifies gaps.

</details>

<details>
<summary><b>📤 codeflow export</b> - Export plan for agents</summary>

```bash
codeflow export <plan-id> [options]

Arguments:
  plan-id              ID of the plan to export

Options:
  -f, --format <fmt>   Export format (markdown, json, cursor)
  -o, --output <path>  Output file path
  -p, --phase <num>    Export specific phase only

Examples:
  codeflow export plan-123
  codeflow export plan-123 --format cursor
  codeflow export plan-123 --phase 1 -o phase1.md
  codeflow export plan-123 --format json -o plan.json
```

Exports plan in formats optimized for AI coding agents.

</details>

<details>
<summary><b>📋 codeflow list</b> - List all plans</summary>

```bash
codeflow list [options]

Options:
  -s, --status <status>  Filter by status (ready, in-progress, completed)

Examples:
  codeflow list
  codeflow list --status ready
  codeflow list --status in-progress
```

Shows all generated plans with their status.

</details>

<details>
<summary><b>🔍 codeflow show</b> - Display plan details</summary>

```bash
codeflow show <plan-id> [options]

Arguments:
  plan-id              ID of the plan to display

Options:
  -p, --phase <num>    Show specific phase only

Examples:
  codeflow show plan-123
  codeflow show plan-123 --phase 2
```

Displays detailed information about a specific plan.

</details>

---

## ⚙️ **Configuration**

CodeFlow stores configuration in `.codeflow/config.json`:

```json
{
  "version": "1.0.0",
  "projectRoot": "/path/to/your/project",
  "plansDirectory": "plans",
  "cacheDirectory": ".codeflow/cache",
  "excludePatterns": [
    "node_modules/**",
    "dist/**",
    "build/**",
    ".git/**"
  ],
  "ai": {
    "provider": "openai",
    "model": "gpt-4o",
    "maxTokens": 4096,
    "temperature": 0.7
  },
  "verification": {
    "strictMode": false,
    "ignoreWarnings": false,
    "autoFix": false
  }
}
```

### **Supported AI Models**

| Provider | Models | API Key |
|----------|--------|---------|
| **OpenAI** | `gpt-4o`, `gpt-4-turbo`, `gpt-3.5-turbo` | `OPENAI_API_KEY` |
| **Anthropic** | `claude-sonnet-4-20250514`, `claude-opus-4-20250514` | `ANTHROPIC_API_KEY` |

---

## 🏗️ **Project Structure**

After initialization, your project will have:

```
your-project/
├── .codeflow/
│   ├── config.json          # Configuration
│   ├── metadata.json        # Project metadata
│   └── cache/               # Cached analysis
├── plans/
│   ├── plan-123.json        # Plan data (JSON)
│   ├── plan-123.md          # Plan markdown
│   └── plan-123-export.md   # Exported plan
├── src/                     # Your source code
└── ...
```

---

## 🎭 **Supported Frameworks**

<div align="center">

| Frontend | Backend | Mobile | Full-Stack |
|----------|---------|--------|------------|
| React | Express | React Native | Next.js |
| Vue | Fastify | Expo | Nuxt |
| Angular | NestJS | Flutter | Remix |
| Svelte | Koa | Ionic | SvelteKit |

</div>

---

## 🔥 **Advanced Features**

### **🎨 Custom Templates**

Create custom plan templates:

```bash
# Create template
nano .codeflow/templates/my-template.md

# Use template
codeflow plan "Task" --template my-template
```

### **🔗 Integration with CI/CD**

```yaml
# .github/workflows/verify-plan.yml
name: Verify Implementation
on: [pull_request]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm install -g codeflow-cli
      - run: codeflow verify ${{ github.event.pull_request.title }}
```

### **📊 Analytics & Insights**

```bash
# View project insights
codeflow insights

# Export metrics
codeflow metrics --export metrics.json
```

---

## 🤝 **Integrations**

### **Cursor IDE**

```bash
# Generate plan
codeflow plan "Add feature"

# Export for Cursor with checklist
codeflow export plan-123 --format cursor

# In Cursor: Load the exported file and start coding!
```

### **VS Code + GitHub Copilot**

```bash
# Export as markdown
codeflow export plan-123 --format markdown

# Use as context in Copilot Chat
```

### **Claude Code (Anthropic)**

```bash
# Export with Claude-optimized format
codeflow export plan-123 --format cursor

# Paste into Claude Code interface
```

---

## 📊 **Comparison**

| Feature | Without CodeFlow | With CodeFlow |
|---------|-----------------|---------------|
| **Planning** | Ad-hoc, in your head | Structured, AI-powered |
| **Context Loss** | Frequent | Minimal |
| **Quality** | Inconsistent | Consistent & Verified |
| **Rework** | 30-40% of time | < 10% of time |
| **Documentation** | Often missing | Auto-generated |
| **Team Collaboration** | Unclear intent | Clear plan to follow |

---

## 🎓 **Best Practices**

### ✅ **Do's**

- 🎯 Be specific in your task descriptions
- 📋 Review generated plans before implementing
- ✅ Verify after each phase
- 💾 Keep plans under version control
- 📝 Add context about your project structure

### ❌ **Don'ts**

- 🚫 Don't skip the initialization step
- 🚫 Don't ignore verification warnings
- 🚫 Don't make large changes without a plan
- 🚫 Don't forget to set your API key
- 🚫 Don't ignore complex tasks - break them down!

---

## 🐛 **Troubleshooting**

<details>
<summary><b>❓ CodeFlow not initialized</b></summary>

**Error**: `CodeFlow is not initialized in this directory`

**Solution**:
```bash
cd your-project-directory
codeflow init
```

</details>

<details>
<summary><b>❓ API Key not found</b></summary>

**Error**: `No AI API key found`

**Solution**:
```bash
# For OpenAI
export OPENAI_API_KEY="sk-..."

# For Anthropic
export ANTHROPIC_API_KEY="sk-ant-..."

# Or create .env file
echo "OPENAI_API_KEY=sk-..." > .env
```

</details>

<details>
<summary><b>❓ Plan generation fails</b></summary>

**Solution**:
1. Check your API key is valid
2. Ensure you have internet connection
3. Try with a simpler description first
4. Check API rate limits

</details>

---

## 🚧 **Roadmap**

- [ ] 🌐 Web dashboard for plan management
- [ ] 🔌 VS Code extension
- [ ] 🤖 More AI provider support (Google Gemini, etc.)
- [ ] 📱 Mobile app for plan review
- [ ] 🔄 Git integration for auto-verification
- [ ] 📊 Advanced analytics and insights
- [ ] 🎨 Custom themes and styling
- [ ] 🌍 Multi-language support

---

## 🤝 **Contributing**

We love contributions! 🎉

1. 🍴 Fork the repository
2. 🌿 Create your feature branch (`git checkout -b feature/amazing`)
3. 💻 Make your changes
4. ✅ Test thoroughly
5. 📝 Commit (`git commit -m 'Add amazing feature'`)
6. 🚀 Push (`git push origin feature/amazing`)
7. 🎯 Open a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## 📄 **License**

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License - Copyright (c) 2026 Nishant Gaurav
```

---

## 💬 **Support & Community**

<div align="center">

### Get Help & Connect

[![GitHub Issues](https://img.shields.io/badge/Issues-Report%20Bug-red?logo=github)](https://github.com/Codewithevilxd/codeflow-cli/issues)
[![GitHub Discussions](https://img.shields.io/badge/Discussions-Ask%20Question-blue?logo=github)](https://github.com/Codewithevilxd/codeflow-cli/discussions)
[![Email](https://img.shields.io/badge/Email-Contact-green?logo=gmail)](mailto:codewithevilxd@gmail.com)

</div>

---

## 🙏 **Acknowledgments**

- 💡 Inspired by [Traycer](https://www.traycer.ai/)
- 🤖 Powered by OpenAI and Anthropic
- 🌟 Built with TypeScript, Commander.js, and Chalk
- ❤️ Thanks to all contributors

---

## 👨‍💻 **Author**

<div align="center">

### **Nishant Gaurav**

[![GitHub](https://img.shields.io/badge/GitHub-@Codewithevilxd-black?logo=github)](https://github.com/Codewithevilxd)
[![Email](https://img.shields.io/badge/Email-codewithevilxd@gmail.com-red?logo=gmail)](mailto:codewithevilxd@gmail.com)

</div>

---

## 🌟 **Star History**

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=Codewithevilxd/codeflow-cli&type=Date)](https://star-history.com/#Codewithevilxd/codeflow-cli&Date)

</div>

---

<div align="center">

### ⚡ **Plan Your Flow, Code With Confidence** ⚡

**Made with ❤️ by [Nishant Gaurav](https://github.com/Codewithevilxd)**

*If CodeFlow makes your life easier, consider giving it a ⭐ on GitHub!*

[⬆ Back to Top](#-codeflow-cli)

---

**© 2026 CodeFlow CLI • [MIT License](LICENSE) • [Report Issue](https://github.com/Codewithevilxd/codeflow-cli/issues)**

</div>
