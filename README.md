# Datum CAD: a CAD tool for AI agents

CAD MCP server and agent skill. Text to STEP and STL, including 3D printable brackets, mounts and enclosures. Describe a part; get a checked CAD model, STEP and STL files, and a parts list that says what to make and what to buy. No account or API key.

| Agent | Install |
|---|---|
| Any agent with skills | `npx skills add datum-cad/datum` |
| Claude Code | `/plugin marketplace add datum-cad/datum` then `/plugin install datum-cad@datum` |
| Gemini CLI | `gemini extensions install https://github.com/datum-cad/datum` |
| Claude, ChatGPT and other MCP clients | add `https://datum-cad.com/agent/connector` |
| Local MCP (stdio) | `npx -y datum-cad mcp` |
| Terminal | `npx -y datum-cad "<what to make>" --out parts` |

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=datum&config=%7B%22url%22%3A%22https%3A//datum-cad.com/agent/connector%22%7D)

## Support

prosser@datum-cad.com or [open an issue](https://github.com/datum-cad/datum/issues).

## Examples

- "A wall bracket in 6061 aluminium, 80 x 50 x 4 mm with two 6 mm holes and a 40 mm flange"
- "A round adapter plate 120 mm diameter, 8 mm thick, four 6.6 mm holes on a 90 mm bolt circle and a 20 mm centre bore"
- "A 3D-printable wall-mounted holder for a 38 mm flashlight"

Designs are private links that only their holder knows. [Website](https://datum-cad.com/) · [Terms](https://datum-cad.com/terms) · [Privacy](https://datum-cad.com/privacy)
