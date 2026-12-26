---
name: emacs
description:
  Operate an Emacs session through emacsclient, including inspecting and editing
  buffers, visiting files, and evaluating Emacs Lisp. Use when the user asks to
  work in Emacs or explicitly requests emacsclient.
---

# Operate Emacs with emacsclient

Use the user's existing Emacs server and honor the requested scope of work.
`emacsclient` requires a running Emacs server; check that the executable is
available and probe the intended server with a harmless expression:

```sh
env -u ALTERNATE_EDITOR emacsclient --eval '(emacs-version)'
```

If the user specifies a server, pass its socket name with `--socket-name` or its
authentication file with `--server-file` consistently on every call. If
connection fails, report the error and the server requirement; do not start a
new daemon or fall back to another editor implicitly. `ALTERNATE_EDITOR` can
otherwise trigger a fallback, so unset it for calls in this workflow.

## Inspect and operate

- Use `--eval` for Emacs Lisp and inspect its result and exit status. For
  example, `(mapcar #'buffer-name (buffer-list))` lists buffer names. Inspect
  the relevant buffer's file name, modified state, and contents before editing;
  identify it explicitly rather than assuming the current buffer is the target.
- Use `--no-wait` when asking Emacs to visit a file without blocking until the
  user finishes editing it. Choose a frame or display only when needed for the
  requested operation. Visiting a file can change the visible Emacs state.
- For buffer edits, use the existing buffer and preserve unrelated unsaved
  changes. Save only when requested or clearly implied by the task; do not
  revert, kill, or overwrite a modified buffer to resolve ambiguity. Check the
  resulting buffer and save status, and report what changed.
- Evaluate only Lisp needed for the user's request. Lisp evaluation can have
  arbitrary side effects; a request to inspect state does not authorize edits.
  Avoid commands that wait for interactive minibuffer input in a noninteractive
  client call.
- Treat paths and buffer contents as data, not Lisp or shell code. Quote shell
  arguments safely and serialize values as Lisp strings rather than
  interpolating untrusted text into expressions. For complex inputs, use
  separate arguments and consume them with `server-eval-args-left`; ensure all
  such arguments are consumed even if evaluation fails, so they are not
  evaluated as Lisp forms.

The GNU Emacs manual documents
[emacsclient options](https://www.gnu.org/software/emacs/manual/html_node/emacs/emacsclient-Options.html).
