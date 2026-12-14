# dsh-tiaforge — connect DSH to Siemens TIA Portal

**A DSH plugin (DeepSeek Harness) that connects the agent to a real Siemens TIA Portal project.**
Install once and the agent can read blocks, create FB/FC/DB, write SCL and ladder, compile, download to
simulation and read back to verify. Supports TIA Portal **V17 / V18 / V19 / V20 / V21**.

中文说明：[README.md](README.md)

## How it connects

There are exactly two links:

```
DSH  ←  this plugin  →  TiaLink gateway  →  TIA Portal
```

The gateway runs on the same Windows machine as TIA Portal (Openness is a local COM API — it cannot be
called remotely). It ships as an installer, so **there is no Openness MCP server to build and no exe path
to fill in**. The plugin already contains the endpoint `http://127.0.0.1:8080/mcp`; start the gateway, tell
the agent that address, and it writes the config itself.

If you already run a community Openness backend (for example
`bulaofen0036-coder/TIA_Portal_Openness_MCP`), keep using it — the difference here is that you do not need
one: the gateway and the plugin are installed together.

**How a program gets into TIA Portal:** not by pasting code into the editor and not by dragging a file in.
Blocks go in as **SimaticML (XML)** through `tialink_import` over Openness (`tialink_export` takes them back
out) — SCL, LAD, FBD and STL all use that path. Then compile, then read the block interface back to check it.

## Free read-only, licence for writes

- **Without a licence: read-only.** Connect, browse the project tree, read block source and interfaces,
  read hardware configuration and tag tables, run compile diagnostics. No licence file needed.
- **Writes need a licence**: creating blocks, editing code, changing configuration, compiling, downloading.
- Four cloud services (documentation search, cloud simulation, LadDoc, ladder rendering) each come with a
  free quota; they are optional.

## Install

```bash
dsh plugin --profile web add dsh-tiaforge
```

Or from the DSH plugin panel: search `dsh-tiaforge` → install → fully quit and reopen DSH.

48 tools are registered on the plugin side — 21 for reading a project, 10 for the project knowledge graph,
3 for ladder specs, 11 for writes and changes, 2 for simulation, 1 generic passthrough. The full list, with
usage notes, is in the Chinese [README.md](README.md#装了哪些工具48-项按活分组).

## Do I need to know PLC programming?

You do not need to write code, but you need to be able to read a compile result. Generating a program that
compiles is not the same as generating one that is correct, so the workflow is built around verification:
compile diagnostics, read the block back, run it in the cloud simulator (executed per scan cycle), and export
a rollback point before touching anything. Saving is your decision. Writes need a licence; reading does not.

The part that still needs a human is the last one: whether the logic is right for that machine.

## Requirements

- Windows (Openness is Windows-only)
- Siemens TIA Portal installed (V17–V21)
- The Windows account running DSH must be in the local group `Siemens TIA Openness`, then sign out and back in
- TIA Portal must allow Openness access (a security setting from V17 on)

## What it is not

A third-party plugin by [HuiZhi](https://hubwiz.com), **not an official DeepSeek product**. `dsh` here means
DeepSeek Harness — not a Linux distributed shell and not the German exam.

## Links

- Gateway / licence: https://tia.hubwiz.com/tia-link
- npm: https://www.npmjs.com/package/dsh-tiaforge
- Issues: https://github.com/tia-forge/dsh-tiaforge/issues

MIT licensed.
