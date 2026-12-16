# 🐍 PyFront

<h3 align="center">Build modern interactive web applications using Python, including frontend logic that actually runs in the browser.</h3>

<p align="center">
  A Python-native frontend and full-stack framework that brings real Python execution to the browser.
</p>

<p align="center">
  <a href="https://pyfront-website.onrender.com/">Website</a> ·
  <a href="https://pypi.org/project/pyfront-web/">PyPI</a> ·
  <a href="https://github.com/pyfront/pyfront">Source Code</a> ·
  <a href="https://pyfront-website.onrender.com/docs">Documentation</a>
</p>

<p align="center">
  <a href="https://pypi.org/project/pyfront-web/">
    <img src="https://img.shields.io/pypi/v/pyfront-web?label=PyPI&color=3775A9" alt="PyPI version">
  </a>
  <a href="https://pypi.org/project/pyfront-web/">
    <img src="https://img.shields.io/pypi/pyversions/pyfront-web" alt="Python versions">
  </a>
  <a href="https://github.com/pyfront/pyfront">
    <img src="https://img.shields.io/github/stars/pyfront/pyfront?style=flat" alt="GitHub stars">
  </a>
  <img src="https://img.shields.io/badge/Release-Public%20Alpha-orange" alt="Public Alpha">
</p>

---

## What is PyFront?

PyFront is a Python-native frontend and full-stack framework designed to make Python a first-class language for building modern interactive web applications.

Traditional frontend development often requires developers to work across multiple languages and technologies, typically combining Python on the backend with JavaScript or TypeScript on the frontend.

PyFront takes a different approach.

It brings actual Python execution into the browser using **Pyodide and WebAssembly**, allowing developers to build interactive frontend experiences with Python while connecting to a Python backend through an ASGI-based architecture.

The goal is simple:

**Write your application in Python. Build your interface in Python. Run frontend logic directly in the browser.**

PyFront is being developed to connect the flexibility of Python with the capabilities of modern web applications.

## Why PyFront?

Python has a mature ecosystem for backend development, automation, scientific computing and application logic. However, building browser-based interfaces traditionally requires switching to a separate frontend language and ecosystem.

PyFront aims to reduce that separation.

With PyFront, developers can work with a Python-native application model across the frontend and backend.

The framework combines:

- Browser-side Python execution.
- Python-native UI components.
- Reactive application state.
- Backend integration through ASGI.
- Browser and server communication.
- Graphics and interactive visual experiences.
- Developer tooling for Python-based workflows.

Rather than treating Python as merely a backend language, PyFront brings it directly into the browser.

---

## Core Capabilities

### 🐍 Python in the Browser

Execute actual Python code in the browser using Pyodide and WebAssembly.

PyFront uses a browser-side Python runtime rather than translating application logic into a JavaScript frontend application.

### 🧩 Python-Native Components

Build application interfaces using Python components and a Python-oriented development model.

Create reusable interface elements and organize applications using framework components.

### ⚡ Reactive State

Build interactive applications with reactive state management.

Update interface behavior in response to application state changes using Python-oriented APIs.

### 🔗 Full-Stack Python Architecture

Connect browser-side Python with a Python backend through an ASGI-based application architecture.

Keep frontend and backend application logic within a Python-focused development workflow.

### 🔄 RPC and WebSockets

Communicate between browser-side application logic and the backend using RPC and WebSocket capabilities.

Support interactive experiences that require communication between client and server.

### 🎨 Graphics and Visual Experiences

PyFront includes capabilities for browser-based visual experiences:

- Canvas graphics.
- SVG rendering.
- Three.js integration.
- Interactive visual components.
- 3D browser experiences.

### 🛠️ Developer Tooling

PyFront includes command-line tooling and application development utilities designed around Python workflows.

The goal is to make creating, running, checking and developing PyFront applications straightforward.

---

## Architecture

PyFront combines browser-side Python execution with a Python backend.

```text
                 PYFRONT APPLICATION
                         |
              Python Application Code
                         |
              +----------+----------+
              |                     |
         Browser Side          Server Side
              |                     |
        Pyodide Runtime          CPython
              |                     |
        Python Components        ASGI
              |                     |
        Reactive State          Backend Logic
              |                     |
        Browser APIs            RPC / WebSockets
              |                     |
              +----------+----------+
                         |
                    Web Browser
