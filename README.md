# Advanced JSON Studio for Claude Code

JSON tools and a skill that tells Claude when to use them. Claude sees the shape of a file first and then takes
only the values it needs, so a large file does not have to be read into the conversation.

```
/plugin marketplace add godwinjk/advanced-json-studio-claude
/plugin install json-studio@advanced-json-studio
```

Then ask as usual: "What is in orders.json?", "What changed between these two files?", "Repair this JSON".

- **Tools:** outline, query (jq, JSONPath, JMESPath), format and repair, compare, convert, types, JSON Schema, and
  paging and searching in NDJSON files of any size.
- **Needs:** Node 18 or later. Without Node, install [`ajs`](https://advancedjsonstudio.com/cli/) and run `ajs setup`.
- **Free and Pro:** outline is always free; the other tools share a daily free allowance. Pro has no limit. If VS Code
  or IntelliJ is Pro on this computer, the plugin is too.
- **Privacy:** the tools read your files on your computer and don't upload them. Claude sees what the tools return,
  as with anything it reads. Once a day the tools read the free limits from our server, sending
  only their name and version. There are no usage statistics.
- **Services it contacts:** npm or our website, to get the program; our server, once a day, as above; and Polar, our
  payment partner, only if you activate a Pro key: it gets the key and this computer's name. Your key and email are then
  saved on this computer. Your JSON is not sent to any of them.

## What is in here

This repository is the small plugin that connects Claude Code to the tools. The tools are the npm package
[`advanced-json-studio-cli`](https://www.npmjs.com/package/advanced-json-studio-cli), which Claude Code gets on first use. The files here are
MIT; the package has [its own licence](https://advancedjsonstudio.com/cli/LICENSE.txt).
