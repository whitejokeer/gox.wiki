# 🚀 GOX Framework Wiki

> **Build server-driven web apps with the elegance of Vue/Svelte, powered by Go + HTMX**

[![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat&logo=go)](https://go.dev)
[![HTMX](https://img.shields.io/badge/HTMX-2.0-3D72D7?style=flat)](https://htmx.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

## 🎯 What is GOX?

GOX is a modern web framework that brings single-file components to Go, combining the simplicity of server-side rendering with the developer experience of modern frontend frameworks.

```html
<!-- components/user_card.gox -->
<template>
  <div class="card" hx-get="/user/{{.User.ID}}/details">
    <h3>{{.User.Name}}</h3>
    <p>{{.User.Email}}</p>
  </div>
</template>

<style scoped>
  .card { 
    border-radius: 8px; 
    padding: 1rem;
    cursor: pointer;
  }
</style>

<go>
type Props struct {
    User models.User
}

func Render(ctx context.Context, props Props) any {
    return props
}
</go>
```

## ✨ Key Features

- 📦 **Single-File Components** - HTML, CSS, and Go logic in one `.gox` file
- 🔥 **Instant Hot Reload** - See changes without losing state
- 🤖 **AI-Powered CLI** - Generate code, migrate from React, get suggestions
- 🔒 **Secure by Default** - Cookie-based auth, CSRF protection built-in
- 📱 **Zero JavaScript** - Full interactivity with HTMX, no client-side state
- 🎨 **Scoped Styling** - CSS isolation without runtime overhead
- 🚀 **Production Ready** - Compiles to a single binary, deploys anywhere

## 🏃 Quick Start

```bash
# Install GOX
go install github.com/gox-framework/gox/cmd/gox@latest

# Create a new project
gox init myapp

# Start developing
cd myapp && gox dev

# Your app is now running at http://localhost:3000 🎉
```

## 📚 Documentation

### Getting Started
- [[Installation](https://claude.ai/chat/Installation)](./Installation)
- [[Tutorial: Build a Blog in 10 Minutes](https://claude.ai/chat/Tutorial-Blog)](./Tutorial-Blog)
- [[Project Structure](https://claude.ai/chat/Project-Structure)](./Project-Structure)
- [[Configuration](https://claude.ai/chat/Configuration)](./Configuration)

### Core Concepts
- [[Components (.gox files)](https://claude.ai/chat/Components)](./Components)
- [[Routing](https://claude.ai/chat/Routing)](./Routing)
- [[State Management](https://claude.ai/chat/State-Management)](./State-Management)
- [[Authentication](https://claude.ai/chat/Authentication)](./Authentication)

### Advanced Topics
- [[Microservices](https://claude.ai/chat/Microservices)](./Microservices)
- [[AI Agents](https://claude.ai/chat/AI-Agents)](./AI-Agents)
- [[Testing](https://claude.ai/chat/Testing)](./Testing)
- [[Deployment](https://claude.ai/chat/Deployment)](./Deployment)

### API Reference
- [[CLI Commands](https://claude.ai/chat/CLI-Reference)](./CLI-Reference)
- [[Component API](https://claude.ai/chat/Component-API)](./Component-API)
- [[Middleware](https://claude.ai/chat/Middleware)](./Middleware)
- [[Helpers](https://claude.ai/chat/Helpers)](./Helpers)

## 🎯 Why GOX?

### If you're coming from...

**React/Vue/Svelte** → You'll love the single-file components and hot reload, without the complexity of hydration and state management.

**Go + Templates** → Finally, a way to organize your views with proper scoping and modern DX.

**Rails/Laravel** → Similar productivity with type safety and single-binary deployment.

## 🛠️ Examples

### Basic Examples
- [[Hello World](https://github.com/gox-framework/examples/tree/main/hello-world)](https://github.com/gox-framework/examples/tree/main/hello-world)
- [[Todo App](https://github.com/gox-framework/examples/tree/main/todo)](https://github.com/gox-framework/examples/tree/main/todo)
- [[Blog](https://github.com/gox-framework/examples/tree/main/blog)](https://github.com/gox-framework/examples/tree/main/blog)

### Real-World Apps
- [[E-commerce](https://github.com/gox-framework/examples/tree/main/ecommerce)](https://github.com/gox-framework/examples/tree/main/ecommerce)
- [[Dashboard](https://github.com/gox-framework/examples/tree/main/dashboard)](https://github.com/gox-framework/examples/tree/main/dashboard)
- [[SaaS Starter](https://github.com/gox-framework/examples/tree/main/saas)](https://github.com/gox-framework/examples/tree/main/saas)

## 🤝 Contributing

We love contributions! Check out our [[Contributing Guide](https://claude.ai/chat/CONTRIBUTING)](./CONTRIBUTING) to get started.

### Good First Issues
- [[Add missing tests](https://github.com/gox-framework/gox/labels/good%20first%20issue)](https://github.com/gox-framework/gox/labels/good%20first%20issue)
- [[Documentation improvements](https://github.com/gox-framework/gox/labels/documentation)](https://github.com/gox-framework/gox/labels/documentation)
- [[New examples](https://github.com/gox-framework/gox/labels/examples)](https://github.com/gox-framework/gox/labels/examples)

### Development Setup
```bash
git clone https://github.com/gox-framework/gox
cd gox
make dev
```

## 🗺️ Roadmap

### Currently Working On (v0.1.0)
- ✅ Basic `.gox` parser
- ✅ CLI with init/dev commands
- 🚧 Hot reload system
- 🚧 Authentication middleware
- 📋 Storybook mode

### Next Up (v0.2.0)
- 📋 AI agents with Genkit
- 📋 VS Code extension
- 📋 Component marketplace
- 📋 Production optimizations

See our [[full roadmap](https://claude.ai/chat/Roadmap)](./Roadmap) for more details.

## 💬 Community

- **Discord**: [[Join our server](https://discord.gg/gox-framework)](https://discord.gg/gox-framework)
- **Twitter**: [[@goxframework](https://twitter.com/goxframework)](https://twitter.com/goxframework)
- **Blog**: [[blog.gox-framework.dev](https://blog.gox-framework.dev/)](https://blog.gox-framework.dev)
- **Stack Overflow**: [[#gox-framework](https://stackoverflow.com/questions/tagged/gox-framework)](https://stackoverflow.com/questions/tagged/gox-framework)

## 📄 License

GOX is MIT licensed. See [[LICENSE](https://claude.ai/chat/LICENSE)](./LICENSE) for details.

The GOX Pro features (AI agents, premium templates) require a [[commercial license](https://gox-framework.dev/pricing)](https://gox-framework.dev/pricing).

## 🙏 Acknowledgments

GOX is built on the shoulders of giants:
- The Go team for an amazing language
- [[HTMX](https://htmx.org/)](https://htmx.org) for making HTML cool again
- Vue/Svelte for the single-file component inspiration
- Our amazing [[contributors](https://claude.ai/chat/Contributors)](./Contributors)

---

<p align="center">
  Made with ❤️ by developers, for developers
</p>

<p align="center">
  <a href="https://gox-framework.dev">Website</a> •
  <a href="./Getting-Started">Docs</a> •
  <a href="https://github.com/gox-framework/gox">GitHub</a> •
  <a href="https://discord.gg/gox-framework">Discord</a>
</p>