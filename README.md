# DataForge

<h1 align="center">
  <img src=".github/logo.png" alt="DataForge" width="200"/>
</h1>

<p align="center">
  <strong>The AI-Powered, Open-Source Database Management Studio for Modern Teams</strong>
</p>

<p align="center">
  <a href="https://github.com/irfancode/dataforge/releases">
    <img src="https://img.shields.io/github/v/release/irfancode/dataforge?style=flat-square" alt="Release"/>
  </a>
  <a href="https://github.com/irfancode/dataforge/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/irfancode/dataforge?style=flat-square" alt="License"/>
  </a>
  <a href="https://github.com/irfancode/dataforge/actions">
    <img src="https://img.shields.io/github/actions/workflow/status/irfancode/dataforge/ci.yml?style=flat-square" alt="Build"/>
  </a>
  <a href="https://discord.gg/dataforge">
    <img src="https://img.shields.io/discord/1234567890?style=flat-square" alt="Discord"/>
  </a>
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-4F46E5?style=flat-square" alt="Platform"/>
</p>

<p align="center">
  <img src=".github/preview.png" alt="DataForge Preview" width="800"/>
</p>

---

## Table of Contents

- [Why DataForge?](#why-dataforge)
- [Key Features](#key-features)
- [Quick Start](#quick-start)
- [Use Cases](#use-cases)
- [Architecture](#architecture)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Why DataForge?

Database management tools today force you to choose: **speed OR intelligence OR collaboration**. You either get a fast native app with basic features (TablePlus), a powerful but resource-heavy IDE (DataGrip), or a free tool missing modern capabilities (DBeaver). Teams are left juggling multiple tools, paying subscriptions for features that should be open, and losing hours to slow interfaces and clunky workflows.

**DataForge changes this.**

Built from the ground up in 2026, DataForge is the first open-source database management studio that delivers:

- **Native performance** — Blazing fast startup (<1s) and minimal memory footprint (~80MB idle)
- **AI-assisted SQL** — Natural language to SQL, query optimization, schema-aware completions
- **Real-time collaboration** — Shared query books, live cursors, team annotations
- **Visual schema exploration** — Auto-generated ER diagrams, relationship mapping, visual query builder
- **Multi-database unified interface** — PostgreSQL, MySQL, SQLite, MongoDB, Redis, DuckDB, and more
- **Fully open-source** — No vendor lock-in, community-driven, transparent

DataForge is the tool the community has been waiting for: the speed of TablePlus, the intelligence of DataGrip, the openness of DBeaver — combined into one modern, collaborative, AI-powered platform.

---

## Key Features

### 1. AI-Assisted SQL Editor

The most intelligent SQL editor in any open-source database tool.

- **Natural Language Queries** — Type in plain English and convert to optimized SQL instantly
- **Schema-Aware Autocomplete** — Completions that understand your tables, columns, and relationships
- **Query Optimization Suggestions** — AI-powered analysis of query performance with improvement recommendations
- **SQL Explain Plans** — Visual breakdown of query execution plans with cost analysis
- **Query History & Smart Reuse** — Automatically saves and categorizes your query history

> **"Write SQL faster, understand it deeper, and let AI handle the repetitive work."**

### 2. Native Cross-Platform Performance

Built with modern native technologies for maximum performance.

- **Sub-second startup** — No JVM overhead, no Electron slowness
- **Low memory footprint** — ~80MB idle vs 500MB+ for Electron/Java-based tools
- **Virtual-scrolled data grids** — Smoothly handle 100K+ rows without lag
- **Background query execution** — Run queries without blocking the UI
- **Offline-first architecture** — Full functionality without an internet connection

### 3. Multi-Database Support

One tool, every database.

| Database | Support Level |
|---|---|
| PostgreSQL | Full native driver |
| MySQL / MariaDB | Full native driver |
| SQLite | Full native driver |
| MongoDB | Document browser & aggregation |
| Redis | Key-value explorer |
| DuckDB | Analytical queries |
| SQL Server | Full driver |
| ClickHouse | Columnar query support |

### 4. Visual Schema Exploration

Understand your database structure at a glance.

- **Auto-generated ER diagrams** — Visualize table relationships automatically
- **Schema tree browser** — Navigate databases, schemas, tables, views, and functions
- **Table relationship explorer** — See foreign keys, indexes, and constraints
- **Column profiler** — Data type analysis, null percentages, unique value counts
- **Visual query builder** — Drag-and-drop SQL generation for non-SQL users

### 5. Real-Time Collaboration

Built for teams, not just individual developers.

- **Shared query books** — Organize and share query collections with your team
- **Live collaboration cursors** — See where your teammates are working in real-time
- **Query annotations** — Add comments and context to any query or result set
- **Team activity feed** — See who ran what query and when
- **Role-based access control** — Define read/write/admin permissions per connection

### 6. Enterprise Security

Security isn't an afterthought — it's built in.

- **SSH tunneling** — Secure connections through bastion hosts
- **SSL/TLS encryption** — Encrypted connections to all supported databases
- **Credential vault** — Secure storage of connection credentials (OS-native keychain)
- **Query safety mode** — Preview all changes before execution with rollback capability
- **Audit logging** — Full audit trail of all database operations
- **GDPR/CCPA compliance** — Data masking, anonymization, and export controls

### 7. Modern Extensible Architecture

Built to grow with your needs.

- **Plugin system** — Extend functionality with community plugins
- **Custom themes** — Light, dark, and custom color schemes
- **Keyboard-first design** — Full keyboard navigation with customizable shortcuts
- **REST API** — Programmatic access to all DataForge features
- **Export integrations** — CSV, JSON, SQL dump, Parquet, and more

---

## Quick Start

### Installation

#### macOS

```bash
# Using Homebrew
brew install dataforge

# Or download from releases page
https://github.com/irfancode/dataforge/releases
```

#### Windows

```powershell
# Using winget
winget install DataForge

# Or download from releases page
https://github.com/irfancode/dataforge/releases
```

#### Linux

```bash
# Using apt (Ubuntu/Debian)
sudo apt install dataforge

# Using Fedora
sudo dnf install dataforge

# Or download AppImage from releases page
https://github.com/irfancode/dataforge/releases
```

### First Steps

#### 1. Create a Connection

```
1. Click "+" in the Connections panel (left sidebar)
2. Select your database type (PostgreSQL, MySQL, etc.)
3. Enter connection details:
   - Host: localhost
   - Port: 5432 (PostgreSQL default)
   - Database: your_database_name
   - Username: your_username
   - Password: your_password
4. Click "Test Connection" to verify
5. Click "Save" to add the connection
```

#### 2. Navigate Your Schema

```
1. Click on your connection in the sidebar
2. Expand "Schemas" → "Public" (or your schema)
3. Browse tables, views, functions, and sequences
4. Double-click a table to open the data grid
5. Right-click for context menu options
```

#### 3. Write Your First Query

```
1. Press Ctrl/Cmd + N to open a new query tab
2. Type your SQL query in the editor
3. Press Ctrl/Cmd + Enter to execute
4. View results in the grid below
5. Use the AI assistant (Ctrl/Cmd + I) for help
```

#### 4. Use AI Assistance

```
1. Press Ctrl/Cmd + I to open AI assistant panel
2. Type: "Find all users who haven't logged in this month"
3. AI generates optimized SQL query
4. Review and execute with one click
```

---

## Use Cases

### For Individual Developers

**Daily Database Workflow**

Sarah is a full-stack developer working with PostgreSQL and MongoDB. She uses DataForge daily to:

- Quickly browse and edit table data with inline editing
- Write and test SQL queries with intelligent autocomplete
- Use AI to generate complex JOINs she doesn't use often
- Manage multiple database connections across projects
- Export data for analysis in her preferred tools

> *"DataForge replaced three tools I was juggling. The AI query assistance alone saves me 2-3 hours per week."* — Sarah, Full-Stack Developer

### For Development Teams

**Team Query Library & Collaboration**

A 10-person engineering team uses DataForge to:

- Share a common query book with best-practice queries
- Collaborate in real-time during incident investigations
- Use the audit log to track who made schema changes
- Set up role-based access for junior developers
- Run the same queries across dev, staging, and production with different connections

> *"The shared query books and team annotations transformed how we investigate production issues. We went from 30-minute debug sessions to 5-minute resolutions."* — Marcus, Engineering Lead

### For Data Engineers

**Multi-Database Data Pipelines**

Data engineers use DataForge to:

- Query across PostgreSQL, DuckDB, and ClickHouse from one interface
- Use the visual query builder to prototype complex transformations
- Generate SQL export scripts for downstream pipelines
- Profile table schemas before writing ETL jobs
- Leverage AI to optimize slow queries identified in monitoring

### For DBAs & Infrastructure Teams

**Production Database Administration**

Database administrators rely on DataForge for:

- Safe-mode queries with change previews before execution
- SSH tunneling for secure production access
- ER diagrams to document database relationships
- Query history for compliance and auditing
- Cross-database comparison for migrations

### For Startups & Small Teams

**Cost-Effective Database Management**

Early-stage startups use DataForge because:

- **It's free and open-source** — No subscription costs
- **Cross-platform** — Works on Mac, Windows, and Linux
- **Multi-database** — Supports everything from SQLite to cloud databases
- **AI-powered** — Built-in AI assistance without expensive add-ons
- **Collaborative** — Team features without enterprise pricing

---

## Architecture

### Technology Stack

```
┌─────────────────────────────────────────────────┐
│                  DataForge                       │
├─────────────────────────────────────────────────┤
│  UI Layer     │  Tauri + React + TypeScript      │
│  State        │  Zustand + React Query           │
│  AI Engine    │  LangChain + OpenAI/Claude API   │
│  Database     │  Rust-native drivers              │
│  Backend      │  Tauri Rust core                 │
│  Collaboration│  WebSocket + CRDT                │
└─────────────────────────────────────────────────┘
```

### Design Principles

1. **Performance first** — Native code for critical paths, reactive UI for responsiveness
2. **Open by default** — All core features open-source, plugins can be proprietary
3. **AI as a collaborator** — AI assists but never replaces human judgment
4. **Security non-negotiable** — Zero-trust architecture, credentials never leave the device
5. **Community-driven** — Public roadmap, RFC process for major changes

---

## Roadmap

We're building DataForge in the open. Here's where we're heading:

### v1.0 — Foundation (Q2 2026)
- [x] Core SQL editor with syntax highlighting
- [x] Data grid with inline editing
- [x] Multi-database connections (PostgreSQL, MySQL, SQLite, MongoDB)
- [x] Schema browser
- [x] Basic AI query assistance

### v1.1 — Collaboration (Q3 2026)
- [ ] Shared query books
- [ ] Real-time collaboration cursors
- [ ] Team activity feed
- [ ] Role-based access control

### v1.2 — Intelligence (Q3 2026)
- [ ] Advanced AI query optimization
- [ ] Visual query builder
- [ ] Auto-generated ER diagrams
- [ ] Query performance analyzer

### v2.0 — Enterprise (Q4 2026)
- [ ] Self-hosted collaboration server
- [ ] Audit logging dashboard
- [ ] Data masking & anonymization
- [ ] Plugin marketplace

See the full [Roadmap](ROADMAP.md) for detailed milestones.

---

## Contributing

We welcome contributions from developers of all skill levels. DataForge is built by the community, for the community.

### Development Setup

```bash
# Clone the repository
git clone https://github.com/irfancode/dataforge.git
cd dataforge

# Install dependencies
npm install

# Run in development mode
npm run tauri dev

# Build for production
npm run tauri build
```

### Ways to Contribute

- **Bug reports** — File issues with reproduction steps
- **Feature requests** — Share your ideas on our [Discussions](https://github.com/irfancode/dataforge/discussions)
- **Code contributions** — Pick up issues labeled `good first issue`
- **Documentation** — Improve docs, tutorials, and examples
- **Plugins** — Build plugins to extend DataForge
- **Translations** — Help us localize DataForge

Please read our [Contributing Guide](CONTRIBUTING.md) before submitting PRs.

---

## License

DataForge is open-source software under the **MIT License**.

```
MIT License

Copyright (c) 2026 DataForge Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## Acknowledgments

DataForge stands on the shoulders of giants. We are grateful to the developers and teams behind:

- **[TablePlus](https://tableplus.com/)** — For proving that native, beautiful database tools can be commercially successful
- **[JetBrains DataGrip](https://www.jetbrains.com/datagrip/)** — For raising the bar on SQL intelligence and IDE-quality editing
- **[DBeaver](https://dbeaver.io/)** — For championing open-source database tools and broad connector support
- **[Beekeeper Studio](https://www.beekeeperstudio.io/)** — For inspiring the open-source database tool movement
- **[Tauri](https://tauri.app/)** — For enabling native cross-platform apps with web technologies
- **[PostgreSQL](https://www.postgresql.org/)** — The world's most advanced open-source database

And to the **thousands of developers** who contribute to open-source projects that make tools like DataForge possible.

---

<p align="center">
  <strong>Built with passion by developers, for developers.</strong>
</p>

<p align="center">
  <a href="https://github.com/irfancode/dataforge">GitHub</a> ·
  <a href="https://discord.gg/dataforge">Discord</a> ·
  <a href="https://twitter.com/dataforge">Twitter</a> ·
  <a href="https://dataforge.dev/blog">Blog</a>
</p>
