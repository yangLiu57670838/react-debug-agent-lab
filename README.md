# React Debug Agent Lab

An exploratory study of how code context changes React debugging. The agent receives an error log or problem report, reads the deployed commit that produced it, and returns the likely file, root cause, and a suggested fix.

The method, cases, and acceptance criteria are in [prd.md](prd.md). This file records the two code-review passes the study runs.

## Review passes

The study runs a **per-file pass** and a **cross-file pass** as independent conditions. Both use the same model, system prompt, and diagnosis schema. The condition decides which pass runs. A third condition, log only (C1), gives the model the error log or problem report and neither pass.

Each case is run under every condition. Scores are compared afterward. The passes are not stages of one review.

### Per-file pass (C2)

The model sees the error log plus the one source file named in the stack trace, read at `commit_sha`. It takes a single model step. Repository tools stay off.

If the input names no source file, this pass receives only the log or report, and the run is flagged.

Use this pass for a bug that lives in the file the stack trace already names:

| Case | What the pass can see |
|---|---|
| B1 React hook | The component file with the `useEffect` dependency |
| B2 Fetch error | The file that parses the response |
| B3 Component | The file that reads `user.profile.name` |
| B5 Security | The file that renders with `dangerouslySetInnerHTML` |

The pass is one file, one call, and a small token cost. It cannot see a provider, a parent, or any other file the stack trace does not name.

### Cross-file pass (C3)

The model starts with the error log only. It then chooses files through `list_files(path)` and `read_file(path)`. Both tools are fixed to the deployed `commit_sha`. The loop stops when the model can fill the diagnosis, or after 8 tool calls. The 8th result returns to the model with tools turned off, and that visit can only produce the diagnosis.

Each model visit sees the error log and the tool results so far. A blocked path or a tool error is still a result, and it still counts toward the 8.

This is the pass for a cause that sits outside the file named in the stack trace:

| Case | What the pass is for |
|---|---|
| B4 Context API | The provider setup lives outside the file in the stack trace |
| B6 False alarm | Extra files are available, and the correct result is still no code change |

B1, B2, B3, and B5 run on this pass too. The comparison shows whether the extra files change the answer, the token count, the cost, or the latency.

### How the two passes differ

| Dimension | Per-file pass (C2) | Cross-file pass (C3) |
|---|---|---|
| Scope | The single file named in the stack trace | Files the model lists and reads, at most 8 tool calls |
| Context | Log plus that file, loaded before the model call | Log first; file text arrives only as tool results |
| Tools | Off | `list_files`, `read_file`, both pinned to `commit_sha` |
| Model steps | One | One per loop visit, then a diagnosis with tools off |
| Primary benefit | Fast, low token use, enough when the cause is in the stack-trace file | Can reach a cause in another file, such as the B4 provider |
| Main limitation | Blind to bugs outside that file | More tokens, higher cost, higher latency, and a chance of inventing a bug on B6 |
| Best for | B1, B2, B3, B5 | B4, and the cost comparison on every case |

### Shared rules

- One graph serves both passes. C2 preloads the implicated file and removes the tool edge. C3 preloads nothing and leaves the tool edge on.
- Both passes read only the deployed commit. Later edits to the repo do not change a run.
- Both passes return the same diagnosis fields: `code_bug_found`, `file_path`, `root_cause`, `explanation`, `proposed_fix`, `confidence`, and `evidence`.
- `list_files` and `read_file` reject `.env`, secrets, deployment files, and any path outside the allowlist. The rejection text is the next observation.
- The cross-file pass reads chosen files one at a time. It does not load the repository, the dependency tree, or an architectural summary into the prompt.
