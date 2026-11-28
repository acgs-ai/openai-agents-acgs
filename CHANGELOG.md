# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/). Entries for new releases are generated with `cz bump`.

## [Unreleased]

### Security

- A control character inside a tool name, an argument name or an argument value could hide a rule keyword.
  Python treats several of them as whitespace (vertical tab, form feed, U+001C to U+001F, NEL), so inside a
  word they split the word in two: `del<VT>ete` did not match a `delete` keyword and the call was allowed.
  A name or value that contains one control character (category Cc, except tab, newline and carriage return)
  is now also rendered with it removed and with it as a space, and rules are matched against every
  rendering. This also applies to identifier values such as `skip<NUL>_audit`.
- **Behaviour change:** a tool name, argument name or value with more than one such control character is
  denied, because each one could be a separator or sit inside a word, and no fixed set of renderings covers
  every combination. For a nested argument, the characters in all its names are counted together. This also
  denies text with raw terminal colour codes and text with several form feeds. Pass your own
  `tool_call_formatter` if your tools legitimately receive such values.
- Checking whether an argument value is a single identifier no longer takes exponential time on crafted
  values.

Not covered:

- Tab, newline and carriage return, and whitespace characters that are not control characters, such as
  no-break space, U+2028 or ideographic space. They are always read as word separators, like an ordinary
  space, so `del<CR>ete` and `del<NBSP>ete` do not match a `delete` keyword.
- Any other invisible character. Only control characters are handled here. Zero-width space and similar
  characters are not removed by acgs-lite 3.x, and characters such as the Hangul filler (U+3164) are not
  removed by any supported acgs-lite version.
- Values and argument names that are not strings, mappings or sequences (for example `bytes`, sets or
  dataclass instances). They are rendered with `str()`, which may escape control characters.

## 0.2.0 (2026-11-20)

### Added

- Offline `examples/deny_and_audit.py`: one allowed and one denied OpenAI Agents SDK tool call, with an
  application decision trail from the SDK's tool input guardrail results.
- Regression coverage for nested JSON-native arguments and bytes/bytearray formatting against acgs-lite 4.0.0.

### Changed

- Prepare the adapter's 0.2.0 release candidate. The default test environment resolves acgs-lite 4.0.0;
  the CI `test-min` job keeps testing the 3.0.1 floor. Runtime support remains `acgs-lite>=3.0.1,<5`.
- Document the compatibility matrix and clarify that the adapter does not issue signed receipts.

## 0.1.0 (unreleased)

### Added

- `ACGSToolGuard`, which checks OpenAI Agents SDK function tool calls against an ACGS constitution with two
  documented per-tool mechanisms: a tool input guardrail (`input_guardrail`, named `acgs`) that runs right before
  the tool executes, and a `needs_approval` policy that pauses the run with a `ToolApprovalItem` when ACGS requires
  review.
- `govern_agent(agent)`, which applies the guard to every `FunctionTool` of an agent in place, and raises
  `UngovernedToolsError` for hosted tools, built-in execution tools and local MCP servers without the guardrail
  (`allow_ungoverned=True` logs a warning instead). `govern_tool(tool)` returns a governed copy of one tool.
- Blocked calls are never sent for approval and are rejected with `reject_content`, or end the run with
  `on_deny="raise"`. Approved calls are checked again before they run, and a blocking rule still rejects them.
- `on_review` (`"approve"` or `"deny"`) for calls that only match review rules. A tool's own `needs_approval`
  still applies to allowed calls.
- Local MCP server support through `tool_input_guardrails=[guard.input_guardrail]` (openai-agents 0.22.1 and later).
- Fail-closed handling: any error while evaluating a call rejects it instead of ending the run.
- `format_tool_call`, the documented text representation of a tool call that ACGS rules are evaluated against.
