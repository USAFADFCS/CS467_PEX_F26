# CS 467 — PEX 1 (`wget2`)

Starter repository. **The assignment write-up on the course site is the spec** — read it first;
this file only tells you what is in the repo and how to run things.

## What you write

| Path | What |
|---|---|
| `client/client.c` | your client — asks the server for a file and saves it |
| `server/server.c` | your server — serves the requested file, then waits for the next client |
| `server/one.txt` | the test file the server serves (leave it alone) |

Both `.c` files start as a skeleton with a header comment. **Fill the header out before you write
any code** — it has two required entries:

- **Development platform** — the OS, architecture, and host you developed and tested on, specific
  enough that your instructor could reproduce your build. Required on every submission; it is a
  fact about your environment, so it is never "None."
- **Documentation** — WHAT help you received, WHERE on the assignment, WHO gave it, and HOW you
  used it. If you received none, write "None." A vague or missing statement costs 5%.

All C follows the **DFCS C Programming Standard v3.0** (camelCase, 4-space indent, K&R braces,
named constants rather than magic numbers, defensive error checking).

## Building

From inside `client/` or `server/`:

    gcc -Wall -Werror client.c -o client
    gcc -Wall -Werror server.c -o server

`-Werror` is not optional — a warning is an error in this course. VS Code's build task
(Terminal → Run Build Task) runs the same command.

## Running

Start the server first, in its own terminal, then the client in a second terminal:

    cd server && ./server 8097
    cd client && ./client 127.0.0.1 8097 one.txt

The server keeps running and serves one client after another; Ctrl+C stops it.

## `exe/` — the working solution

Prebuilt, known-good binaries so you can see the expected behaviour before writing your own, and
so you can complete the GateCheck. **Use the folder matching the machine you are working on:**

| Folder | For |
|---|---|
| `exe/linux_x86_64/` | Intel/AMD Ubuntu VM — the normal case |
| `exe/linux_arm64/` | Ubuntu VM on an Apple-silicon host |
| `exe/macos_arm64/` | macOS natively on Apple silicon |

The Linux binaries are statically linked, so they run regardless of your distro's GLIBC version.
`client/` and `server/` are separate folders inside each one **on purpose**: the client saves its
download under the same filename, so running both in one folder would overwrite the server's copy
of `one.txt`.

They may need the execute bit after cloning:

    chmod +x exe/<your-arch>/server/server exe/<your-arch>/client/client

## GateCheck

A successful transfer prints two lines on each side beginning `GateCheck-->`. Those lines carry
values produced by the run itself, and they are what you paste into the GateCheck quiz — so you
have to actually run the pair. They print on success only; a file-not-found run produces none.

Run the server **in a terminal**, not redirected to a file. Redirected, its output is
block-buffered and the marker lines can be lost when you stop the process.
