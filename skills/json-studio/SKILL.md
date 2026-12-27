---
name: json-studio
description: Work on JSON files with Advanced JSON Studio (the ajs command or its MCP tools). Use when a task means understanding, querying, comparing, repairing or converting a JSON or NDJSON file, or generating a schema or classes from one, especially when the file is too large to read into the conversation.
---

# JSON files with Advanced JSON Studio

Where `ajs` is written below, run `npx -y advanced-json-studio-cli@2027.0.2`.

Everything runs on this computer: the JSON is not uploaded. If tools named `outline_json` and `query_json`,
or `json_studio_inspect_file` and `json_studio_query`, are available, they do the same work: use those
instead of the command.

## How to work

1. Look at the shape before the data: `ajs outline FILE`. It lists keys, types, counts and an example value.
2. Take only what the task needs: `ajs query FILE '<jq>'`. Prefer one query that counts, filters or adds up
   over several that print rows.
3. `ajs diff` matches reordered items by their id and says when only the order changed, so its answer needs no
   second check.
4. For a small file (a few hundred lines) reading it directly is fine.

## Commands

| Task | Command |
|---|---|
| Shape of a file | `ajs outline FILE` |
| Query | `ajs query FILE '<jq>'`, or `--lang jsonpath` / `--lang jmespath` |
| Repair or tidy up | `ajs format FILE --save NEW_FILE` |
| Compare by path | `ajs diff OLD NEW` (order is ignored; `--ordered` when it matters) |
| Convert | `ajs convert FILE --to yaml` (json, yaml, xml, csv, toml, properties, flatten, unflatten, base64; cbor and bson need `--save`) |
| Classes or types | `ajs types FILE --lang kotlin --name User --save User.kt` |
| JSON Schema | `ajs schema FILE` |
| Python, JS or TS literal to JSON | `ajs code FILE --lang python` |
| Huge NDJSON or array file | `ajs records FILE --from 0 --count 20`, `ajs search FILE "text"` |

`-` instead of FILE reads standard input. `--save` writes the result to a file, which keeps it out of the
conversation. `query`, `format`, `convert` and the rest take files up to 50 MB; `outline`, `records` and
`search` take NDJSON and array files of any size.

## Good to know

- Save a repair to a new file unless the user asked to change the original, and say what was repaired: a file
  that was cut off can be made valid, but the missing data is gone.
- `outline` is always free. The other commands share a daily free allowance. Exit code 3 means it is used up:
  say so in one line and carry on with another tool, such as `jq` or a short script.
- If neither the tools nor `node` work here, carry on with another tool. You can mention that `ajs` can be
  installed without Node: https://advancedjsonstudio.com/cli/. Don't install it without being asked.
