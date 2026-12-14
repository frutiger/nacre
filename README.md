# nacre

A set of git-shell-commands to create and enumerate repositories, and to run
sandboxed, network-policed agent sessions against them.

## Commands

There is one command, and logging in runs it: git-shell executes `help` at
login, `help` is a three-line exec of `nacre`, and `nacre` opens a menu.
Everything is in that menu — repositories and their projects, creating a
repository, the user-wide host policy, credentials, and updating these
commands themselves.

```
nacre:
  1. create
  2. work
  3. user hosts file
  4. login
  5. update
[2]> 
```

Pick from a numbered list; a blank line takes the default, and Ctrl-C (or
Ctrl-D) steps back out. Every menu has a default, and the prompt shows it: a
row number in brackets (`[2]> ` above), a bracketed value (`default branch
[main]: `), or a capital letter (`[y/N]`, `[S]kip`). Backing out of the top
menu lands at git-shell's own `git> ` prompt, where `help` or `nacre` re-enters
and `exit` ends the session.

Any list longer than ten rows pages itself, with `prev...` at 0 and `next...`
just past the last row; rows stay numbered 1–10 on every page, so a number means
the same row wherever you are. Nothing opts in, so the lists that grow on their
own — repositories, and a repository's projects — never run off the top of the
terminal. A list opens on the page holding its default; on any other page the
prompt is a bare `> `, and a blank line just asks again.

`nacre <repo>` opens straight at one repository, skipping the picker. With no
terminal at all — which is not how this host is used, but is what a stray
`ssh <host> help` would get — the menu would be useless, so it prints the names
instead.

`git-shell-commands/` holds four files, but only three are commands — every
*plain* filename in it is something a user can type, and the menu already
reaches everything else:

| file | |
|---|---|
| `nacre` | the menus, the policy engine, the proxy and the sandbox |
| `help` | a three-line exec of `nacre` |
| `update` | the deliberate exception — see below |
| `menu.py` | the numbered lists and prompts, imported by `nacre` |

`menu.py` is not a command: git-shell refuses any name containing a dot, so a
module can sit beside the commands without becoming one. It needs nothing on
the path — `nacre` runs from that directory, so its own directory is already
there.

### Menu entries

- **create** — create a bare repo `<name>.git`, asking for its name (which has
  no default) and then its default branch (`main` if left blank)
- **projects** *(default)* — browse repositories (each tagged `running/total`; ones
  with running projects first, by when a running project's log last changed,
  then the rest by most recent HEAD commit, ones with no commits yet last; the
  first is the default) and their projects; see below
- **user hosts file** — **edit** *(default)* or **show** the user-wide host
  policy layered under every project's own (see Host policy)
- **login** — renew an agent type's credentials by re-running its login flow
  outside any sandbox, asking for the type when there is more than one
  (`claude` by default). Running sessions pick the new credentials up; exited
  ones need **resume**
- **update** — update these commands themselves: fetch their repo's remote, then
  pick a revision reachable from the remote HEAD to switch to (`>` marks the
  current one; the newest is the default), 10 per page. Checkouts are
  detached, so this rolls forward or back freely; the new revision runs the
  next time you enter the menu

`update` is also a command of its own, and is the only thing that is not
`nacre`. It is the way back from a revision whose `nacre` does not run: at that
point nothing in that file works, including every route back out of it, so the
escape hatch has to be a script that never touches it — which rules out
importing `menu.py` as much as it rules out running `nacre`. That is why it
keeps its own copy of the picker, and why the menu shells out to the script
rather than duplicating it in the other direction.

### Project actions (under **projects**)

From a repository you pick **new project** or an existing one; the default is
the running project whose log changed last, or **new project** when none is
running. From a project you pick an action. Only actions valid in the
project's current state are shown, and the first — **watch** when running,
**resume** when stopped — is the default:

- **new project** — pick a branch (the repository's default branch by
  default), then a revision on it (its first-parent history, newest first; the
  tip by default), to start from; then name the project (a fresh `projN` if
  left blank), clone `<repo>` at that revision on a detached HEAD (nacre never
  creates a project branch), seed the agent type's host policy, start the
  session, and watch from the new project's menu. A repository with one branch
  skips the branch list, and one with none (just created) skips both. Backing
  out of the revisions returns to the branches. A repository with no projects
  skips the list and opens these pickers directly; backing out then returns to
  the repository list. The type (`claude`, the only one today, so it is not
  asked) is fixed for the project's life; with more than one, the default is
  the type of the repository's newest project.
- **watch** *(running)* — show a live table of every host:port the proxy has
  allowed or denied this session, newest attempt first, with a **BY** column
  naming the file that decided: `p` the project's hosts, `u` the user-wide
  ones (blank when neither did: a disallowed port, or a park that timed out).
  It also decides each host queued in `.pending/`: **a**llow,
  **d**eny, **w**ildcard (allow `*.parent`), or **s**kip *(default)*, which
  decides nothing: the host's next request parks and asks again. A `u` prefix
  (`ua`, `ud`, `uw`) writes the decision to the user-wide file instead. Ctrl-C
  returns to the menu; the session keeps running. If the session dies instead
  (a crash, or expired credentials), watch reports it with the last log
  lines — pointing at **login** when it looks like an auth failure — and
  returns to the menu.
- **resume** *(stopped)* — restart the session, then watch.
- **stop** *(running)* — stop the session and its proxy.
- **erase** *(stopped)* — delete the checkout and its metadata. Confirms first
  (no by default) if that would lose uncommitted changes or commits held
  nowhere else.
- **sync** — push the project's committed work to a branch of its repository,
  then keep the project *(default)* or stop the session (if running) and
  erase it. See below.
- **diff** — pick an old revision from the one the project started at to its
  `HEAD` (newest first; the start by default), then what to diff it to: the
  checkout itself *(default)*, which includes uncommitted changes and
  untracked files, or a newer revision. The diff between them is paged, so
  the defaults show everything the project has done. Backing out of the new
  end returns to the old, and viewing returns to the old to pick again. Untracked files go into a throwaway copy of the index, so this is
  safe while the session runs.
- **commits** — page the project's git log: `HEAD`'s history back to the
  revision the project started at, which is the last entry. Uncommitted
  changes are **diff**'s.
- **edit hosts** — edit `.hosts` in `$EDITOR`; the draft is validated before it
  replaces the policy, so an invalid file never lands. An invalid draft offers
  to **e**dit again *(default)* or **a**bandon.
- **show hosts** — print the project's policy followed by the user-wide one
  (plus any undecided `? host` lines).
- **session log** — print the session + proxy log.

## Sync

An agent can't push from inside the sandbox, so integration happens from the
outside: nacre pushes the checkout's work to a branch of the canonical repo.
First it asks what becomes of the project once its work is pushed:

- **keep the project** *(default)* — it carries on, and so does its session
  if running. Uncommitted changes don't stop a sync: they stay in the
  checkout, unpushed, and with them a sync can only keep the project, so it
  says so and skips this question; or
- **erase the project** (**stop and erase** when running) — its work now
  lives in the repository, so the session stops and the project is erased.

Then where the work goes. Nothing is forced unless you pick a force-push.
The choice is one of these, and the first row is the default:

- **fast-forward `<branch>`** — offered for each branch whose tip is on the
  checkout's first-parent history (so, a project started from a branch's tip
  whose branch has not moved since), default branch first; nothing is recorded
  at project creation, it is worked out from ancestry when you sync;
- **new branch...** — `HEAD` as it is, history and all, on a branch that does
  not exist yet: it asks for the name (the project's name if left blank), which
  must be valid and not taken. The default when nothing can be fast-forwarded;
- **new root (squashed)...** — only when erasing: a new branch, named the
  same way, whose history starts over: one parentless commit holding
  `HEAD`'s tree and authorship, with a message it asks for (`HEAD`'s if
  left blank); or
- **new root (keep commits)...** — only when erasing: a new branch, named the
  same way, holding only the project's own commits (`HEAD`'s first-parent
  history back to the revision it started at), recommitted in a line whose
  oldest has no parent.
  Each keeps its tree, authorship, dates and message; a merge keeps what it
  merged, but not the side history. Not offered to a project that started
  with no commits, which is a root already; or
- **force-push `<branch>`** — offered for each existing branch (default branch
  first), but only when nothing can be fast-forwarded: `HEAD` as it is
  replaces the branch, discarding its commits the checkout lacks. The push is
  leased to the tip fetched when the menu was built, so it fails rather than
  drop anything pushed since.

The new roots are for erasing only: their commits are not the checkout's, so
a kept project would carry on from history its new branch does not share,
and the next sync could not fast-forward it.

Then it confirms before pushing: yes by default, but no for a force-push,
whose prompt says how many of the branch's commits it would discard. A
repository with no branches yet offers its (unborn) default branch, so the
first sync gives its `HEAD` something to point at. A refusal — or a failed
push, such as a branch that moved in the meantime — returns to the menu with
nothing erased. A project with nothing the repository lacks just offers to
erase (no by default; not at all with uncommitted changes). What it pushes
is `HEAD` as it was when the menu was built: commits a running session
makes during the prompts are left for the next sync, and an erase finds
them and asks first.

## Layout

Everything lives under the git user's home directory. A repository is a bare
git directory; its projects are checkouts nested inside it:

```
~/<repo>.git/                        canonical bare repository
~/<repo>.git/nacre/<proj>/worktree   project checkout (detached HEAD)
~/<repo>.git/nacre/<proj>/hosts      host policy
~/<repo>.git/nacre/<proj>/start      revision the checkout started at
~/<repo>.git/nacre/<proj>/pending/   hosts awaiting an allow/deny decision
~/<repo>.git/nacre/<proj>/log        session + proxy log
~/.nacre/hosts                       user-wide host policy (optional)
```

Only the checkout is writable inside the sandbox. The session is named
`<repo>/<proj>`, which is how claude.ai/code titles it. (Projects whose
checkout is named after the repo, from an earlier layout, keep it.) Project
names are unique only within a repository, so the menus are always scoped to
one repository. Checkouts are cloned
`--no-hardlinks`, so a session never shares inodes with the canonical object
store.

## Sandbox

**new project** starts the agent headless in the background (for claude:
`claude remote-control`, driven from claude.ai or the Claude app). Sessions are
detached — they survive ssh disconnects, **watch** can re-enter any time, and
**stop** ends one deliberately.

Each session runs inside bubblewrap:

- the filesystem is read-only except the project checkout and the agent's own
  state (`~/.claude`, `~/.claude.json`); integrating a project's work therefore
  means pushing from outside the sandbox, not from within it (what `sync`
  does).
- there is no network namespace; the only route out is a loopback bridge to a
  per-session proxy running outside the sandbox.

## Host policy

The proxy allows CONNECT tunnels to port 443 and forwards absolute-form HTTP(S)
requests (ports 80/443), decided per hostname by the project's `.hosts` file.
CONNECT passes through end-to-end encrypted; absolute-form https gets a
certificate-validated TLS connection originated by the proxy. DNS resolves in
the proxy, so the sandbox needs none.

`.hosts` format: `+ host` allows, `- host` denies, one per line; `#` comments
and blank lines are fine. `*.example.com` matches subdomains (not the apex).
Deny wins, and deny lines must come first so the file reads in precedence
order. Malformed files are refused, never silently fixed.

Besides each project's `.hosts` there is an optional user-wide policy at
`~/.nacre/hosts` (same format, edited or shown from the menu's **user hosts
file**) that applies to every project. The project file takes precedence: the
user file is consulted only for hosts the project's policy does not mention at
all, so a project `+ host` overrides a user-wide `- host` and vice versa.
Hosts decided in neither file are parked as usual; decisions made in
**watch** land in the project's file, or in the user-wide one when prefixed
with `u`.

A request to an undecided host is **parked**: the proxy holds it open and
queues the host in `.pending/`. Deciding (via **watch** or **edit hosts**)
releases it; if the client gives up first, the pending entry survives so a late
decision still covers the retry. Edits apply to running sessions on their next
connection. `.hosts` is the source of truth; `.pending/` is only a hint queue.

## Server prerequisites (Arch)

```sh
pacman -S git openssh python nodejs npm bubblewrap socat iproute2
npm install -g @anthropic-ai/claude-code
```

Install `nacre`, `help`, `update` and `menu.py` in the git user's
`~/git-shell-commands/` — the three commands executable, `menu.py` not — with
`git-shell` as the login shell. The git user needs a claude.ai login, stored
by the menu's **login**: `remote-control` accepts neither `ANTHROPIC_API_KEY`
nor a `claude setup-token` token.
Stored credentials expire eventually: **watch** reports the dead session when
they do, and **login** renews them.
