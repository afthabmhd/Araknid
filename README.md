<div align="center">

<img src="docs/logo.svg" width="80" alt="">

<h1>Araknid</h1>

<p>Software you can see.<br>Import a codebase and read it as a map of blocks, from whole systems down to single functions.</p>

<p><a href="#getting-started"><b>Get started</b></a> &nbsp;·&nbsp; <a href="#what-it-does">What it does</a> &nbsp;·&nbsp; <a href="#more-detail">More detail</a></p>

<img src="docs/carousel.svg" width="100%" alt="Slideshow of the code map, a system opened up, a trace, all levels, search and the dark theme">

<sub>Full size: <a href="docs/screenshots/overview.webp">Overview</a> · <a href="docs/screenshots/inside.webp">Inside a system</a> · <a href="docs/screenshots/trace.webp">Trace</a> · <a href="docs/screenshots/all-levels.webp">All levels</a> · <a href="docs/screenshots/search.webp">Search</a> · <a href="docs/screenshots/dark.webp">Dark theme</a> · <a href="docs/screenshots/import.webp">Import</a> · <a href="docs/screenshots/v1.webp">Araknid v1</a></sub>

</div>

<br>

This repository holds two versions: **Araknid 2.0** in [`araknid2/`](araknid2), shown above, and **Araknid v1** in [`araknid-v1/`](araknid-v1), a block editor for C.

## What it does

<table>
<tr>
<td width="33%" valign="top"><h3>Import anything readable</h3>JavaScript, TypeScript and Python, from a public GitHub repo, a folder upload or a path on the server.</td>
<td width="33%" valign="top"><h3>One block at a time</h3>The map shows what is inside the block you are in. Double-click to go deeper and use the breadcrumb to come back.</td>
<td width="33%" valign="top"><h3>Trace</h3>Click a card to see what uses it on the left and what it uses on the right.</td>
</tr>
<tr>
<td valign="top"><h3>Plain words</h3>Every block gets one line on what it does, from the author’s own comment or from facts in the code.</td>
<td valign="top"><h3>Front end to back end</h3>Calls such as <code>fetch()</code> are linked to the API route that answers them.</td>
<td valign="top"><h3>Seven levels</h3>Systems, modules, files and definitions, then sections, statements and expressions inside a function.</td>
</tr>
</table>

<br>

<img src="docs/banner.svg" width="100%" alt="Araknid v1: a C program built from connected blocks">

<br>

## Getting started

You need Python 3.11 or newer, Node.js 20 or newer, and git. From the project folder:

```bash
cd araknid2/backend
python -m venv .venv
.venv\Scripts\activate          # macOS and Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn araknid.api:app --port 8000
```

And in a second terminal:

```bash
cd araknid2/web
npm install
npm run dev
```

Open http://localhost:5173 and import a project.

> Importing by path lets anyone who can reach the server map folders on it. Set `ARAKNID_ALLOW_LOCAL=0` before sharing or hosting it.

## More detail

<details>
<summary><b>Running Araknid v1</b></summary>
<br>

Araknid v1 is a desktop app. You build a C program by connecting blocks, and it writes the code as you go.

```bash
cd araknid-v1
pip install PyQt5
python main.py
```

Compiling and running programs also needs [GCC](https://gcc.gnu.org) installed. More in the [v1 README](araknid-v1/README.md).

</details>

<details>
<summary><b>Running 2.0 as one server</b></summary>
<br>

```bash
cd araknid2/web
npm run build
```

The backend then serves the built interface too, at http://localhost:8000.

</details>

<details>
<summary><b>What is not there yet</b></summary>
<br>

Araknid 2.0 is a first slice: the map and the engine behind it.

- The **Explain** tab is a placeholder. It will need your own AI key.
- Private GitHub repos cannot be imported yet.
- Links marked "maybe" are guessed by name and can be wrong.

</details>

<details>
<summary><b>How the code is organised</b></summary>
<br>

```
araknid2/backend/    Graph engine and API (Python, tree-sitter, FastAPI)
araknid2/web/        The map (React, React Flow, ELK)
araknid-v1/          The C block editor (Python, PyQt5)
```

The design rules and settings are in the [2.0 README](araknid2/README.md).

</details>

<details>
<summary><b>Tests</b></summary>
<br>

```bash
cd araknid2/backend && python -m pytest
cd araknid2/web && npm run typecheck
```

</details>

<br>

<div align="center"><sub>Built with Python, FastAPI, tree-sitter, React and React Flow</sub></div>
