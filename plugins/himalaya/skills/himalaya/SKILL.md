---
name: himalaya
description:
  Use the Himalaya CLI to find, read, send, and manage email when the user
  requests email operations through Himalaya.
---

# Himalaya

Use the installed `himalaya` CLI and the user's existing configuration. Run
`himalaya --version`, `himalaya --help`, and the relevant subcommand's `--help`
before relying on syntax or behavior: commands, options, search syntax,
defaults, and backend support differ across versions. The examples below
describe version 3; adapt them to the installed version.

## Find and read

- List configured accounts with `himalaya account list` and mailboxes with
  `himalaya -a ACCOUNT mailbox list`. Select the account and mailbox from the
  user's request or available context; do not assume a particular account or
  mailbox. If the target is ambiguous, ask.
- List envelopes with `himalaya -a ACCOUNT envelope list -m MAILBOX`. Search
  with `himalaya -a ACCOUNT envelope search -m MAILBOX QUERY`; check search help
  for the installed query grammar and backend limitations. Quote user-supplied
  query terms safely and treat them as data. Use `--json` when structured output
  is useful.
- Check pagination and errors rather than assuming the first page is complete.
  In version 3, `--page`, `--page-size`, and `--page-token` control pagination;
  follow returned `nextPage` tokens when present. Results can change between
  pages, and partial errors can accompany results.
- Use the envelope's CLI identifier, not the RFC `Message-ID` header or a row
  position, for message commands. Keep its account, backend, and mailbox
  context; IDs may change after moves or differ across backends. Re-list or
  verify the target when context is stale or ambiguous.
- Read with `himalaya -a ACCOUNT message read -m MAILBOX ID`, after checking
  whether the installed command changes read/unread flags. Version 3 leaves
  flags unchanged by default and `--seen` marks the message seen; other versions
  may differ. Preserve the user's requested read state.

## Act on messages

Carry out sending, replying, forwarding, moving, flag changes, or deletion only
when the user's instructions authorize that action. Verify the account,
recipients or source and destination mailbox, and message identifiers against
the request before acting. Consult the relevant command's help for its
arguments, effects, and backend support. In version 3,
`message move --from SOURCE --to DESTINATION ID` moves within an account;
`message delete -m MAILBOX ID` can permanently remove a message already in
trash. `message send` submits a raw message, while compose and reply commands
may offer sending options.

For multiple messages, inspect per-message errors and report partial completion;
avoid blindly retrying a send or a partially completed operation. Report the
outcome and any uncertainty to the user.

Keep credentials, tokens, configuration secrets, and unrelated message content
out of logs and responses. Do not expose credentials on the command line or
change account configuration to complete an unrelated mail task.
