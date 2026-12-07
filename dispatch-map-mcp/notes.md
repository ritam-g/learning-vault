# One MCP tool + dispatch map

> Date: 2026-12-07 · Pattern: Strategy + Registry

## Problem
- One MCP tool per result means 4, 5, 6 tools to write and register
- Every tool description goes into the model's context (more tokens, more wrong picks)
- Letting the prompt decide the answer gives different results each run

## Core idea
- Expose **one** tool: `get_answer(value)`
- **One file per range**, each with its own answer
- A registry picks the file from the number, in code, not in the prompt

## How it works
1. Client calls `get_answer(35)`
2. Registry finds the class where `low <= value < high`
3. That class's `run()` returns the answer
4. No match returns a clear error and the list of valid ranges

## Structure
```
server.py            # the one tool
core/base.py         # Answer interface: name, low, high, run()
core/registry.py     # register, auto-discover, resolve
answers/range_*.py   # one file per range
tests/               # boundaries, gaps, overlaps, bad input
```

## Rules
- Lower bound included, upper bound excluded (`10` belongs to `10-20`)
- Every range file extends `Answer`
- Overlapping ranges: server refuses to start
- Add a range = add a file, nothing else changes

## Trade-offs
- (+) Same input always gives the same output
- (+) Small tool list, small context
- (+) Edit one range without touching the others
- (-) More files to manage
- (-) One tool description must explain everything clearly

## When not to use it
- Answers are only short text: one JSON file is simpler
- Branches need different inputs, permissions, or side effects (read vs write): use separate tools

## Remember
- Boundary tests: 0, 10, 20, 40, 60
- Cover gaps (this setup has no range below 0)
- Log which range ran

## References
- Diagram: [diagram.excalidraw](diagram.excalidraw)
- MCP Python SDK: https://github.com/modelcontextprotocol/python-sdk
