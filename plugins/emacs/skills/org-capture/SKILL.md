---
name: org-capture
description:
  Add tasks or events to Org Agenda using the user's existing org-capture
  templates and Emacs session.
---

# Capture an Org Agenda entry

Use the running Emacs session and the user's existing `org-capture` setup.
Follow the sibling [Emacs skill](../emacs/SKILL.md) for connecting to and
operating the session. Do not assume a particular template key, file, heading,
or TODO keyword.

1. Determine the requested title and any date, time, deadline, scheduled date,
   recurrence, and notes. Resolve ambiguous dates or essential missing details
   with the user; do not invent a time, deadline, or reminder.
2. Inspect `org-capture-templates` and `org-agenda-files` in the running
   session. Select an appropriate existing template and identify its actual
   target. If the choice or target is ambiguous, ask; if no suitable template or
   agenda target exists, explain what is missing rather than changing
   configuration. Check the target buffer's modified state and preserve
   unrelated unsaved work.
3. Invoke `org-capture` with that template and fill the capture buffer with the
   requested details. Use an active timestamp for a dated event, `SCHEDULED` for
   a start date, and `DEADLINE` for a due date as appropriate; preserve the
   template's structure and user's terminology. Use Org's date and scheduling
   commands where practical. Treat supplied text as data, never as executable
   Lisp. Do not run interactive prompts through a blocking noninteractive
   `emacsclient --eval` call; use an interactive Emacs interface when needed.
4. Finalize the capture and verify the resulting entry in its target, including
   its date and time and whether the change was saved. Check that the target is
   included in the agenda; do not claim it appears in the agenda without
   verifying. If capture fails or its result is uncertain, inspect the target
   before retrying to avoid duplicates. Report the result and any unsaved state.

If the server or an interactive interface is unavailable, report the blocker and
leave the user's configuration and agenda files untouched.
