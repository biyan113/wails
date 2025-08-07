# Wails Project Documentation

Welcome to the official documentation for Wails, a powerful framework for building beautiful, cross-platform desktop applications using Go and modern web technologies.

This `README.md` provides a high-level overview of the Wails project. For more detailed information, including blog posts, changelogs, tutorials, and in-depth guides, please refer to the `llms.txt` file included in this repository.

## About Wails

Wails is a lightweight and fast alternative to Electron, designed specifically for Go developers. It enables you to create rich, modern frontends for your Go programs using the web technologies you already know. Unlike other frameworks, Wails does not embed a browser. Instead, it uses the native rendering engine for each platform (WebView2 on Windows, WebKit on macOS), resulting in smaller, more efficient applications.

## Key Features

- **Rich Frontends:** Build your UI with popular frameworks like Svelte, React, Vue, Preact, Lit, or even vanilla JavaScript/TypeScript.
- **Go & JavaScript Interoperability:** Seamlessly call Go methods from your JavaScript code. Wails automatically generates TypeScript models for your Go structs, enabling type-safe data exchange.
- **Native Experience:** Access native elements like menus, dialogs, and theming capabilities (including translucency and dark/light modes).
- **Lightweight & Fast:** No embedded browser means smaller binaries and less memory overhead.
- **Powerful Tooling:** A dedicated CLI simplifies project creation, building, and packaging.
- **Live Development:** Enjoy hot-reloading for both your Go code and frontend assets, powered by Vite.

## Getting Started

The full documentation in `llms.txt` contains detailed guides on:
-   **Installation:** Setting up Wails and its dependencies on Windows, macOS, and Linux.
-   **Creating a Project:** How to use the `wails init` command to start a new project with your chosen frontend framework.
-   **Building & Packaging:** Compiling your application for production and creating distributable packages.

## Community & Contribution

Wails is a community-driven project. You can get involved through:
-   **GitHub:** For reporting bugs and requesting features.
-   **Discord:** To chat with other Wails developers in real-time.
-   **Contributing:** The project welcomes contributions in the form of code, documentation, tutorials, and more.

For more information on any of these topics, please consult the **`llms.txt`** file.
