# PyFront

**Build modern interactive web applications using Python, including frontend logic that actually runs in the browser.**

PyFront is a Python-native frontend and full-stack framework. Write browser UI and application logic in Python, then connect it to a Python ASGI backend when server-side work is needed.

[Website](https://pyfront-website.onrender.com/) · [Documentation](https://pyfront-website.onrender.com/docs) · [GitHub organization](https://github.com/pyfront) · [Framework source](https://github.com/pyfront/pyfront) · [PyPI package](https://pypi.org/project/pyfront-web/)

[![PyPI version](https://img.shields.io/pypi/v/pyfront-web?label=PyPI&color=3775A9)](https://pypi.org/project/pyfront-web/)
[![Python versions](https://img.shields.io/pypi/pyversions/pyfront-web)](https://pypi.org/project/pyfront-web/)
![Public Alpha](https://img.shields.io/badge/Release-Public%20Alpha-orange)

**Public Alpha · `0.1.0a1`** — PyFront is experimental and pre-1.0. Public APIs may change; it is not presented as production-ready software.

## What is PyFront?

PyFront runs frontend application code as Python in the browser using **Pyodide and WebAssembly** inside a dedicated Web Worker. Python components and reactive state drive browser UI; a separate **CPython ASGI backend** handles server-side logic. Browser code is visible to users, so secrets and server-only dependencies belong on the backend.

## Why PyFront?

- Write frontend application logic and UI in Python rather than building the application frontend in JavaScript.
- Compose reusable Python components with reactive state.
- Keep local interactions in the browser and call backend Python explicitly when needed.
- Build interactive web experiences using browser DOM, Canvas, SVG, and optional WebGL graphics.
- Use one Python-oriented workflow for browser UI, backend handlers, and the PyFront CLI.

## Architecture

```mermaid
flowchart LR
    app["Developer Python application"] --> framework["PyFront framework"]
    framework --> runtime["Browser runtime<br/>Pyodide + WebAssembly worker"]
    runtime --> ui["Python components<br/>and reactive state"]
    ui --> browser["Browser DOM, Canvas,<br/>SVG and WebGL"]
    ui <-->|RPC / WebSocket| backend["Python ASGI backend<br/>Starlette + Uvicorn"]
```

Client-side Python runs in the browser worker; server-side handlers run in the ASGI application. RPC and WebSocket communication connects the two execution environments.

## Features

| Capability | What it provides |
|---|---|
| Python components and reactive state | Compose browser interfaces and update them from Python state. |
| Browser-side Python | Execute client logic with Pyodide compiled to WebAssembly in a Web Worker. |
| ASGI backend | Run server-side Python handlers with Starlette and Uvicorn. |
| RPC and WebSockets | Call backend handlers from browser-side Python. |
| Routing and forms | Build multi-page interfaces and interactive forms. |
| Canvas and SVG | Create browser-native 2D graphics and vector interfaces. |
| 3D graphics | Optional Three.js-powered WebGL2 rendering; this capability is still evolving. |
| CLI tooling | Create, run, check, set up, and diagnose PyFront applications. |

These capabilities are part of the public alpha and may evolve before 1.0.

## Installation

Install the published alpha package from [PyPI](https://pypi.org/project/pyfront-web/):

```bash
pip install pyfront-web
```

The distribution is named `pyfront-web`; application code imports it as `pyfront`.

## Quick start

This minimal counter follows the current [official installation guide](https://pyfront-website.onrender.com/docs/installation):

```python
import pyfront as pf

app = pf.App(title="Hello PyFront")


@app.page("/")
def home():
    count = pf.state(0)
    return pf.Page(
        pf.Column(
            pf.Heading("Hello, browser!"),
            pf.Text(lambda: f"Clicks: {count.value}"),
            pf.Button("Increment", on_click=lambda: count.set(count.value + 1)),
        )
    )
```

Save this as `app.py`, then run `pyfront dev app:app`. See the [installation guide](https://pyfront-website.onrender.com/docs/installation) for environment setup and the [application structure guide](https://pyfront-website.onrender.com/docs/quickstart) for client/server organization.

## Technology stack

- **Python 3.11+** for application and backend code.
- **Pyodide and WebAssembly** for browser-side Python execution.
- **Starlette and Uvicorn** for the Python ASGI backend.
- **WebSocket RPC** for browser-to-backend calls.
- **Browser DOM, Canvas, SVG, and WebGL2** for rendering; optional 3D uses self-hosted Three.js.

## Project repositories

- [Framework source](https://github.com/pyfront/pyfront), including the [examples directory](https://github.com/pyfront/pyfront/tree/main/examples).
- [Official website source](https://github.com/pyfront/website).
- [PyFront organization](https://github.com/pyfront).

## Documentation and resources

[Website](https://pyfront-website.onrender.com/) · [Documentation](https://pyfront-website.onrender.com/docs) · [Installation](https://pyfront-website.onrender.com/docs/installation) · [PyPI](https://pypi.org/project/pyfront-web/) · [Issues](https://github.com/pyfront/pyfront/issues) · [Roadmap](https://github.com/pyfront/pyfront/blob/main/docs/roadmap.md) · [Support](../SUPPORT.md)

## Roadmap

- **Completed:** The published roadmap marks the core Python runtime, routing, Canvas/SVG, and 3D milestones through H4.6 complete.
- **In progress:** Developer ecosystem work and the criteria for a stable 1.0 release.
- **Planned:** A component authoring toolkit and plugin system are listed as future work.

See the [full roadmap](https://github.com/pyfront/pyfront/blob/main/docs/roadmap.md) for status details and other planned work. Roadmap items are plans, not release commitments.

## Contributing

Bug reports, feature proposals, and pull requests are welcome. Read the [organization contribution guide](../CONTRIBUTING.md) and follow any additional instructions in the repository you are contributing to.

## Security

Please report vulnerabilities responsibly. Read the [security policy](../SECURITY.md) and use private reporting instructions rather than public issues.

## Community standards

Participation in PyFront repositories is governed by the [Code of Conduct](../CODE_OF_CONDUCT.md).

---

**PyFront · Public Alpha `0.1.0a1`** · [Website](https://pyfront-website.onrender.com/) · [Framework repository](https://github.com/pyfront/pyfront)
