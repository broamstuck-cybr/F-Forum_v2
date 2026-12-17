<p align="center">
  <img width="100%" src=".github/atelier/cover.svg" alt="F-Forum · Archive bridge   /   II" />
</p>

# F-Forum · The Archive Bridge

**A short archival handoff from the original F-Forum to the third-generation codebase.**

`Volume II · Archive, no application to run`

Start with the handoff map, then follow the lineage to the repository you need.

**START HERE**　[Lineage](#evolutionary-bridge) · [Archive inventory](#file-structure) · [Run the current version](#prerequisites-and-usage) · [Project limits](#scope-and-limits)

<p align="center">
  <a href="#evolutionary-bridge"><img src=".github/atelier/action-1.svg" width="122" alt="Origins" /></a>&nbsp;
  <a href="#scope-and-limits"><img src=".github/atelier/action-2.svg" width="122" alt="Scope" /></a>
</p>

<sub><a href="docs/assets/banner.svg">Original archive artwork</a></sub>

Archival transition repository marking the handoff between the original [f-forum](https://github.com/broamstuck-cybr/f-forum) codebase and the active third-generation platform [f_forumv3](https://github.com/broamstuck-cybr/f_forumv3) (deployed at [https://fforum3.vercel.app](https://fforum3.vercel.app)).

---

## Table of Contents

<details>
<summary>Open the full section index</summary>

- [Overview](#overview)
- [Evolutionary Bridge](#evolutionary-bridge)
- [File Structure](#file-structure)
- [Prerequisites and Usage](#prerequisites-and-usage)
- [Scope and Limits](#scope-and-limits)
- [License](#license)

</details>

## Overview

`F-Forum_v2` contains no application source code. Its git history holds a placeholder transition commit (`b2b661b`) with an empty tree after development moved directly into the third rewrite. Rather than deleting the repository or leaving broken links behind, this page documents the full lineage so visitors arriving at `F-Forum_v2` land cleanly on the live codebase.

---

<img src=".github/atelier/chapter-1.svg" width="100%" alt="" />

## Evolutionary Bridge

<p align="center">
  <img src="docs/assets/architecture.svg" alt="F-Forum generational lineage diagram" width="100%" />
</p>

<details>
<summary>Open the Mermaid lineage diagram</summary>

```mermaid
flowchart LR
    V1[f-forum: v1 Origin] --> V2[F-Forum_v2: Empty Archive Bridge]
    V2 --> V3[f_forumv3: Active Repository]
    V3 --> Live[https://fforum3.vercel.app]
```

</details>

| Generation | Repository | Role |
| --- | --- | --- |
| `v1` | [broamstuck-cybr/f-forum](https://github.com/broamstuck-cybr/f-forum) | Initial forum iteration |
| `v2` | `broamstuck-cybr/F-Forum_v2` | Empty archival bridge placeholder (this repository) |
| `v3` | [broamstuck-cybr/f_forumv3](https://github.com/broamstuck-cybr/f_forumv3) | Active codebase, live at [fforum3.vercel.app](https://fforum3.vercel.app) |

---

## File Structure

| Path | Description |
| --- | --- |
| `README.md` | Evolutionary bridge documentation |
| `docs/assets/banner.svg` | Repository header artwork |
| `docs/assets/architecture.svg` | Generational lineage diagram |

---

## Prerequisites and Usage

There is nothing to build or run inside `F-Forum_v2`. If you want to run the application locally or inspect current code, clone `f_forumv3` instead:

```bash
git clone https://github.com/broamstuck-cybr/f_forumv3.git
cd f_forumv3
```

You can also open the live deployment directly at [https://fforum3.vercel.app](https://fforum3.vercel.app).

---

<img src=".github/atelier/chapter-2.svg" width="100%" alt="" />

## Scope and Limits

- This repository is kept solely as a permanent archival redirect between `v1` and `v3`.
- No dependencies, environment variables, build scripts, or runtime services exist in this repository.

---

## License

No standalone `LICENSE` file is present in this placeholder repository; see [f_forumv3](https://github.com/broamstuck-cybr/f_forumv3) for current licensing terms.

---

**Reference points**　[Run the current version](#prerequisites-and-usage) · [Project limits](#scope-and-limits) · [Back to top](#f-forum--the-archive-bridge)
