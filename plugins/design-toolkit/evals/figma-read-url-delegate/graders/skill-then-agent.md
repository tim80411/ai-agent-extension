---
type: tool_order
before:
  tool: Skill
  input_match: '"skill"\s*:\s*"(?:[\w-]+:)?figma-read"'
after:
  tool: Agent
  input_match: 'figma-reader'
weight: 2
---
