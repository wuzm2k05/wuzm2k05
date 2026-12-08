# Hi, I'm Zhaoming Wu 👋

**I build LLM agents that have to work on real hardware.**

Most of my work is about the unglamorous half of agent engineering: making a model that can
*request* an action, while my own code decides whether that action is safe to perform, performs
it, verifies it landed, and reports honestly when it did not.

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)](https://github.com/langchain-ai/langgraph)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

---

## What I'm working on

### 🎛️ Autonomous tuning agent for industrial equipment *(private)*

A LangGraph ReAct agent that tunes a **continuously-running production machine** — a process
where the physics are slow, the parameter space is tight, and a wrong move costs material and
uptime. It reads a full telemetry stream over WebSocket, decides on small parameter adjustments
under hard rate and range limits, and only exits once every process metric is inside its green
band.

What made it interesting to build:

- **The instrument is slower than the model.** Material evaporation lags the heater by tens of
  minutes, so "the temperature has settled" is not the same as "the process has settled." The
  agent has to wait for **both** the thermal curve *and* the yield curves to flatten, on a shared
  deadline — and when that deadline is hit, the tool result says *why*, loudly enough to stop the
  model from retrying something that is still in flight.
- **A model that is wrong is worse than a model that is slow.** Every dispatch runs a three-stage
  pre-check (readable? baseline in range? target in range?) and *refuses* rather than clamping to a
  boundary. Every write is confirmed by reading the setpoint registers back.
- **You cannot test this on the real machine.** So there is a full physics emulator — slow thermal
  response, the coupling between parameters, the lot — that the agent cannot tell apart from the
  plant. Most of the test suite runs against it.
- **Hallucination is invisible here.** If the prompt loses a threshold, the agent does not fail —
  it silently tunes to the wrong target. So a failed prompt build refuses to start the process.
- **The reasoning should not cost context.** I run the model with thinking on when diagnosing, but
  the reasoning trace is pulled off the response and written to its own log — never fed back into
  the next turn. Measured: turning thinking on costs *time* (2× per call), not context.

`Python` · `LangGraph` · `FastAPI` · `SQLite` · 1,300+ tests · runs on SGLang + Qwen3

---

## Projects

| | Project | What it is |
|---|---|---|
| 🧑‍🏫 | **[jca](https://github.com/wuzm2k05/jca)** | A runnable **ReAct coding agent** built with LangGraph + LangChain, written as a short course. Lessons ship as git tags (`t1.0.0` → `t2.0.3`), so you can check out any stage and read exactly what was taught. File tools are confined to a workspace; the shell tool takes one command and explains itself when it refuses. |
| 🎁 | **[bankpoints](https://github.com/wuzm2k05/bankpoints)** | An AI concierge for **ICBC i-Dou points redemption**, running as a WeChat mini-program backend. LangGraph state machine + FastAPI WebSocket, Redis sessions, ChromaDB retrieval over the mall catalogue. Compares prices across stores, places coupon orders, and plans how to earn more points when you are short. |
| 🧩 | **[skills](https://github.com/wuzm2k05/skills)** | Agent **skills** in the `SKILL.md` format — declarative frontmatter, triggers, install hints. Currently a cross-platform book price finder and an office-hardware buyer that distinguishes OEM parts from compatible ones. |
| 📈 | **[stock](https://github.com/wuzm2k05/stock)** | A grid-trading helper for a **Xueqiu** brokerage account: reads the current price against configured levels, keeps a resting buy below and sell above instead of chasing quotes, and emails a digest. Includes a simulator and a real-time runner. |
| 🔀 | **[gojump](https://github.com/wuzm2k05/gojump)** | Old but still my most-starred repo: an HTTP-proxy tunnel in Go, client inside / server outside. My first real network program. |

---

## How I tend to think about agents

> An agent is a **loop**, not a pipeline — and the loop is only as trustworthy as the code that
> performs the action, not the model that requests it.

A few things I've become convinced of after getting them wrong:

- **Separate deciding from doing.** The model proposes; your code disposes. Everything
  interesting — safety, idempotency, audit — lives on the doing side.
- **"Could not measure it" is not "it's fine."** A slope that cannot be computed must not be read
  as a flat line. I have a whole module whose only job is to keep `None` and `0.0` from being
  confused.
- **Silent degradation is the expensive failure.** A skipped check, a threshold that fell back to
  a default, a field that quietly went missing — these cost far more to find than a crash does.
  Refuse to start rather than run on a half-built configuration.
- **Write down why.** Every non-obvious line in my code carries the failure that put it there.

---

## Toolbox

`Python` `Go` `LangGraph` `LangChain` `FastAPI` `WebSocket` `SQLite` `Redis` `ChromaDB`
`vLLM` `SGLang` `Ollama` `Docker` `Nuitka` `Poetry/uv` `pytest`

---

<p align="center">
  <a href="https://github.com/wuzm2k05?tab=repositories">Repositories</a> ·
  <a href="mailto:wuzm2k05@hotmail.com">wuzm2k05@hotmail.com</a>
</p>
