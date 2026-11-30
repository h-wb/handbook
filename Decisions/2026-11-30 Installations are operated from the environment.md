---
area: "[[Homelab]]"
categories:
  - "[[Decisions]]"
summary: A product repo names no secret store; the environment (dotfiles) holds an installation's vault map, values and operator tasks, and repos that do log in depend on the login task optionally instead of extending it.
topics:
  - "[[Workshop]]"
created: 2026-11-30T20:30
---

# Installations are operated from the environment

## Context

miroir's `mise` fails wherever dotfiles is not installed, CI included: `pass:login` extends dotfiles' `proton-login` template, and a missing template fails every command in the repo (`Task 'pass:login' extends template 'proton-login' which was not found`). Its iOS build works around this by running mise from another folder. The repo also holds what is specific to one installation: Proton Pass, the vault's item paths, a session that overrides a pod's own, the in-cluster database hosts its `AGENTS.md` forbids, and the tasks that operate it. home-ops and pipelines extend the same template. dotfiles' [Proton Pass rule](https://github.com/h-wb/dotfiles/blob/master/conf.d/proton-pass/README.md) makes each repo keep its own map and forbids repo-specific maps in dotfiles.

What mise can share across repos was tested before choosing: [Share mise tasks and config across repos](../Resources/Share%20mise%20tasks%20and%20config%20across%20repos.md). The limits that decide it:

- A template cannot come from a remote source, and `extends` cannot be optional.
- A remote task cannot list `secrets`.
- mise reads `[secrets.fnox]` from project files only.
- A map placed in fnox's global config leaks into every `fnox exec` on the machine.
- `depends = [{ task = …, optional = true }]` works, and so do machine-level tasks run with `dir = "{{cwd}}"`.

## Options

| | (a) repo keeps its map, login from a pinned remote | (b) environment holds map and tasks | (c) shared operator repo, pulled as remote tasks | (b′) environment holds map, repo grants by name |
| --- | --- | --- | --- | --- |
| How | `file = "git::…dotfiles.git//conf.d/proton-pass/tasks/login.sh?ref=<sha>"` in each repo | a dotfiles folder: map, values, tasks with `dir = "{{cwd}}"` running `fnox exec -c <map> --only <keys>` | `task_config.includes = ["git::…ops.git//…?ref=<sha>"]` in dotfiles or home-ops | repo keeps `[secrets.fnox]` and `secrets = [...]`; keys come from the machine's global fnox config |
| Loads with no dotfiles (CI) | Yes, if the remote is reachable: `mise tasks ls` fails offline with nothing cached | Yes: the repo names nothing | Yes: the repo names nothing | Yes; granted tasks fail without fnox |
| Vault map | in the public product repo | in dotfiles, read by the machines that apply it | must be local: a remote task cannot reach a file beside it, so the map stays in dotfiles anyway | in dotfiles, rendered to `~/.config/fnox` |
| Installation values | in the product repo | in the map, as Proton Pass items | in the map | in the map |
| Update, supply chain | every repo edits a SHA (a moved tag is never refetched); remote code runs with the session's token | a dotfiles commit; no remote code | a SHA in one place; remote code runs with the token, and cannot be granted secrets, so it calls fnox itself | a dotfiles commit |
| Pods and workstation | template features (lock, usage) copied into each repo; the repo still picks a session | session from the machine's `vars.pass_session` | as (b) | every `fnox exec` on the machine also resolves these keys; one unreachable item fails unrelated calls |
| dotfiles' rule | unchanged | changes: it may hold an installation's map | changes, and adds a repo | changes, and fnox's global config stops being empty |

## Decision

(b), and for the repos that keep a map, an optional dependency in place of `extends`:

- A product repo (miroir) names no secret store: no pass-cli, no Proton Pass variables, no login, no operator tasks, no installation values. `mise tasks ls` and its own tasks work from a clean `HOME`.
- The environment operates an installation: a dotfiles `conf.d` folder holds its fnox map, its non-secret values (as items beside the credentials, so no public repo holds an address) and its operator tasks. Each task runs in the current checkout and receives only its keys through `fnox --if-missing error --non-interactive exec -c "{{ config_root }}/fnox.toml" --only …`, as the miroir collector already does.
- A repo whose purpose is the environment (home-ops) keeps its map and `secrets` grants. Its `pass:login` becomes `depends = [{ task = "proton:login", optional = true }]`, and its session is `{{ vars.pass_session | default(value='home-ops') }}`, so a pod uses its own session and a workstation keeps one Keychain token per repo.
- Remote tasks and remote config stay unused for this: they cannot carry secrets, templates or a map, and they add a network fetch to every fresh clone.

## Consequences

- dotfiles' rule changes. Repos never extend `proton-login`; they depend on `proton:login` optionally. "No repo-specific maps here" becomes: an installation of a general product is operated from a folder here, which holds its map. `proton:login` takes its session from `vars.pass_session` when no argument is given.
- The installation's database hosts and names become fields of an `Automation General` item, which the owner adds: agents' tokens are viewer only.
- Granted output is not redacted. Redaction is mise's, and these tasks run fnox directly.
- The operator tasks are listed in every directory of the machines that load the folder.
- The product's `fnox` credential provider still reads the checkout's `fnox.toml`, so the source-token lines stay in miroir until the provider is removed (HOMEL-174, then an amendment to miroir's decision 011). The operator keys, the cluster profile and `mise.cluster.toml` go now.
- Migration, one pull request per repo: dotfiles first (the folder, the rule, `proton:login`), then miroir (removals, `paseo.json`'s `infra` script, its pages), then home-ops (`pass:login`, the session). pipelines and dawarich-regression follow the same rule later. The steps are on HOMEL-173.
