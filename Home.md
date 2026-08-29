# Ego Browser CLI Architecture

This page introduces the core terms in the Ego Browser CLI architecture and shows how a JavaScript request flows through the system. For native JavaScript API contracts, see [Ego Native API Reference](./Ego-Native-API-Reference).

## Core terms

### `ego-browser`

The command-line entry point for developers and AI agents. Each invocation starts a CLI process that reads a command or script, connects to a running Ego Browser, and prints the result. A normal command exits after returning its result; REPL mode remains active until the user ends the session.

`ego-browser` is not a separate browser engine. Pages, tabs, profiles, and login state remain owned by Ego Browser.

### Browser Process

The main Ego Browser process and the single entry point for CLI requests. It manages real browser pages and multiple Spaces, and starts the Node Service on demand.

The CLI connects directly to the Browser Process. The current architecture does not contain a separate Ego CLI Service process.

### CLI Bridge

A connection between one CLI process and the Browser Process. The CLI submits JavaScript through the bridge. The Browser Process sends the script to a Node Runtime and returns output and exit status through the same bridge.

### REPL

REPL means Read-Eval-Print Loop. In an interactive terminal, run `ego-browser nodejs` without arguments to enter REPL mode:

```sh
ego-browser nodejs
```

The REPL evaluates JavaScript interactively. It reuses the same CLI Bridge and Node Runtime for the session, so variables and global state remain available to later input. Enter `.exit` or press `Ctrl-D` to leave.

### Heredoc

A heredoc submits a complete multiline JavaScript program through standard input. It is the preferred form for AI agents and automation:

```sh
ego-browser nodejs <<'EOF'
const task = await taskSpace('example');
const page = task.page('p1');
await page.goto('https://example.com/');
console.log(await page.snapshot());
EOF
```

Unlike the REPL, a heredoc does not require line-by-line interaction. The CLI reads the complete script, runs it in one Node Runtime, prints the output, and exits. Quote the delimiter as `<<'EOF'` so the shell does not expand `$`, backticks, or other JavaScript content. Do not include REPL commands such as `.cell` or `.end` in a heredoc.

### Node Service

An independent service process started by the Browser Process on demand. It hosts the embedded Node.js environment but does not own tabs or Spaces. One Node Service can host multiple Node Runtimes concurrently.

### Node Runtime

One JavaScript execution environment inside the Node Service. Each Runtime has an independent Node.js environment and receives the native `globalThis.ego` object through EgoBindings.

### EgoBindings

The native JavaScript bridge between a Node Runtime and the Browser Process. It installs `globalThis.ego`, which lets the upper-level SDK access Spaces, tabs, page snapshots, task state, and CDP.

Browser operations execute in the Browser Process. The Node Runtime only executes JavaScript.

### Task Space

An isolated Space used by an AI agent for a browser task. Each Task Space has a numeric ID, window, tabs, and the Profile selected when it was created.

Control can be transferred between the agent and the user. While the user has control, automation operations that require agent control are blocked until the agent takes over again.

### Profile

A browser identity and its data, including cookies, site storage, and login state. A Profile can be selected when a Task Space is created. The Task Space continues using that Profile for its lifetime.

### CDP

Chrome DevTools Protocol, used for lower-level browser automation. EgoBindings sends CDP messages from the Node Runtime to the Browser Process, which validates the Task Space and ownership before dispatching them.

## Request flow

```text
                 Developer / Agent
                         |
                         | ego-browser nodejs
                         v
               +------------------+
               |   CLI Process    |
               +---------+--------+
                         |
                         | CLI Bridge
                         v
+-------------------------------------------------+
|                 Browser Process                 |
|                                                 |
|  +-----------+  +-----------+  +-----------+    |
|  |  Space 1  |  |  Space 2  |  |    ...    |    |
|  | Tabs/Ops  |  | Tabs/Ops  |  |           |    |
|  +-----------+  +-----------+  +-----------+    |
+-------------------------------------------------+
                         |  ^
           Create Runtime|  |ego API / CDP
                         v  |Requests / Results
+-------------------------------------------------+
|                  Node Service                   |
|                                                 |
|  +-----------+  +-----------+  +-----------+    |
|  | Runtime 1 |  | Runtime 2 |  |    ...    |    |
|  | Bindings  |  | Bindings  |  |           |    |
|  +-----------+  +-----------+  +-----------+    |
+-------------------------------------------------+
```

1. A developer or agent starts `ego-browser nodejs`; the CLI Process connects to the Browser Process.
2. The CLI Process submits JavaScript through the CLI Bridge.
3. The Browser Process starts the Node Service on demand and creates a Node Runtime for the script. Multiple scripts can run in separate Runtimes.
4. EgoBindings installs `globalThis.ego` in the Node Runtime.
5. Native Ego API and CDP requests return to the Browser Process, which operates on the real Task Space, window, and tabs.
6. Results travel back along the same path. A normal script exits after printing its output; a REPL keeps accepting input until the user ends the session.
