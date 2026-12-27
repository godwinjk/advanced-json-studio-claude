# Advanced JSON Studio for Claude Code

A skill for working with JSON files. Claude sees the shape of a file first and then takes only the values it needs,
so a large file does not have to be read into the conversation.

Ask as usual: "What is in orders.json?", "What changed between these two files?", "Repair this JSON".

- **What it runs:** the skill tells Claude to use the command `npx -y advanced-json-studio-cli@2027.0.2`, our program from
  [npm](https://www.npmjs.com/package/advanced-json-studio-cli) at exactly this version. Claude Code asks before it runs a
  command, unless you have allowed it.
- **What it does:** outline, query (jq, JSONPath, JMESPath), format and repair, compare, convert, types, JSON Schema, and
  paging and searching in NDJSON files of any size.
- **Needs:** Node 18 or later.
- **Free and Pro:** outline is always free; the other commands share a daily free allowance. Pro has no limit.
- **Privacy:** the program reads your files on your computer and doesn't upload them. Claude sees what it returns, as with
  anything it reads. Once a day it reads the free limits from our server, sending only its name and version. There are no
  usage statistics. [More](https://advancedjsonstudio.com/cli/#privacy)
- **Services it contacts:** npm, to get the program; our server, once a day, as above; and Polar, our payment partner,
  only if you activate a Pro key: it gets the key and this computer's name. Your key and email are then saved on this
  computer. Your JSON is not sent to any of them.

The files here are MIT; the program has [its own licence](https://advancedjsonstudio.com/cli/LICENSE.txt). The version with the tools as an MCP server
is in the [main folder](https://github.com/godwinjk/advanced-json-studio-claude) of this repository.
