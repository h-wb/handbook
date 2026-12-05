---
area: "[[Homelab]]"
categories:
  - "[[Resources]]"
reviewed: 2026-11-30
summary: What mise 2026.11.16 can share across repos (remote tasks, includes, templates, machine-level tasks, optional dependencies, secret grants), tested in a sandbox HOME, with the exact errors.
topics:
  - "[[Workshop]]"
created: 2026-11-30T20:00
---

# Share mise tasks and config across repos

## When to use it

Before a repo takes a task, a template, config or a secret from somewhere it does not own: another repo, a git remote, or the machine's own mise config (dotfiles). Each line below was run with mise 2026.11.16 and fnox 1.48.0 in a throwaway `HOME` outside `/home/paseo`, against a local smart-HTTP git server; the [secrets decision](../Decisions/2026-11-30%20A%20secret%20the%20cluster%20holds%20is%20read%20from%20the%20cluster.md) rests on it.

## What works

| Feature | Minimal example | Result |
| --- | --- | --- |
| Remote file task | `[tasks.x] file = "git::https://github.com/o/r.git//tasks/x?ref=<sha>"` | Runs in the project's directory, takes arguments, its `#MISE` header and the entry's `env` apply. Needs `experimental = true`. Only `https` and `ssh` git URLs: `file://` fails with `No such file or directory`, a dumb-HTTP server with `'dumb' protocol is not supported`. |
| Remote task file or folder | `[task_config] includes = ["git::https://…//tasks/ops.toml?ref=<sha>"]` | Its tasks load. Also `oci::` and `zip::`. |
| Machine-level tasks | a `[tasks]` entry in the global config (a dotfiles layer) | Listed and runnable in every repo, with the repo's `[env]`. They run in the global config's root (`$HOME`) unless `dir = "{{cwd}}"`. |
| Machine-level remote tasks | `task_config.includes` with a `git::` URL in the global config | Reach every repo, and a repo that sets its own `includes` still sees them. |
| Optional dependency | `depends = [{ task = "proton:login", args = ["demo"], optional = true }]` | Runs the machine's task when it exists; without it (CI) the task runs alone. Same with `{ tag = "…", optional = true, env = { … } }`. |
| A key from the machine's fnox | the repo declares `[secrets.fnox]` and `secrets = ["K"]`; `K` is only in `~/.config/fnox/config.toml` | The task receives `K`, redacted. mise asks fnox for the listed keys only. |
| A repo with grants, without fnox | clean `HOME`, no fnox on `PATH` | `mise tasks ls` and non-secret tasks work; a granted task fails: `[secrets.fnox] in …/mise.toml needs the fnox CLI`. |
| Pinning | `?ref=<sha>` | The cache (`MISE_CACHE_DIR/remote-git-tasks-cache`, one clone per URL) never goes stale. Updating is editing the URL. |
| Paranoid mode | `paranoid = true` | Requires `mise trust`, and a commit SHA: `a remote task source must be a git:: URL pinned to a commit sha or an oci:: reference pinned to a digest`. |

## What does not

| Want | Result |
| --- | --- |
| A task template from a remote or included file | `[task_templates]` in a task include fails the whole load: `Error parsing task file: … unknown field 'proton-login'`. Config `include` refuses `[tasks]`, `task_config` and `task_templates`. Templates come only from loaded config files (project, parents, global). |
| A missing template | Fails every command in the repo, `mise run hello` included: `Task 'pass:login' extends template 'proton-login' which was not found. Available templates: (none)`. There is no optional `extends`. |
| `secrets` on a remote task | `task x comes from a remote source (git::…) and cannot list secrets; grant for one run with mise run --secrets-all x or --secrets KEY`. |
| A machine task's grant in a repo without `[secrets.fnox]` | `no secrets source is configured for ~; add [secrets.fnox] to the project's mise.toml`. mise reads `[secrets.fnox]` from project files only. |
| A file shipped next to a remote task | `{{ config_root }}` of a remote task is the including config's root, not the clone, so a remote task cannot reach a map stored beside it. |
| A tag that moves | The cached copy stays at the old commit. `MISE_TASK_REMOTE_NO_CACHE=1` runs the new one without updating the cache; only `mise cache clear` or a new URL refreshes it. |
| Offline | `MISE_OFFLINE=1` does not stop a first fetch of a remote task. With the remote unreachable and nothing cached, `mise tasks ls` fails (`Connection refused`); `mise run` of a local task still works. |
| Keys in fnox's global config, beside other maps | Every `fnox exec` on the machine without `--only` resolves them too, so one unreachable item fails unrelated calls (`fnox --if-missing error exec -c other/fnox.toml` stopped on it). With `--only` it does not. |

## Check it worked

```sh
mise tasks ls                    # in the repo, from a clean HOME: loads, no network needed for local tasks
mise tasks info <task>           # the merged task, its file or remote source
mise secrets ls                  # which keys each task may receive
fnox config-files                # which fnox files a directory merges
```
