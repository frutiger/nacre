# nacre HTTP server

This document describes the concepts, resources and HTTP operations of a web
server that provides the functions of nacre's terminal menus.

In URLs below, `R` stands for `/repos/{repo}` and `P` for
`/repos/{repo}/projects/{proj}`.

## Concepts

### Repositories

A repository is a bare git repository at `~/<repo>.git` in the git user's
home directory. Repository names consist of letters, digits, `.`, `_` and
`-`, and must not start with `.`. A repository is created with a default
branch, which is `main` unless another name is given.

A repository's projects are stored inside it, under `~/<repo>.git/nacre/`.

Repository lists are ordered in three groups:

1. Repositories with running projects, by the most recent change to the
   session or proxy log of one of their running projects.
2. Other repositories with commits, by the commit time of their HEAD.
3. Repositories with no commits, in alphabetical order.

### Projects

A project is a clone of one repository, together with an agent session that
runs in it. Project names follow the same rules as repository names. They are
unique within a repository but not across repositories, so every project URL
includes its repository.

A project's files are in `~/<repo>.git/nacre/<proj>/`:

| Path | Contents |
|---|---|
| `clone/` | the clone: a git repository of its own, with its files checked out |
| `agent_type` | the agent type, written once at creation |
| `base_sha` | the base: the commit the project's work builds on, which is the commit the clone started at or, after a sync, the commit the work was landed on; empty for a project created from a repository with no commits, or landed on `none` |
| `hosts` | the project's host policy |
| `pending/` | one file per host awaiting a decision, containing the requested resource |
| `session.log` | the session's output |
| `proxy.log` | the proxy's output |
| `session_pid`, `proxy_pid`, `proxy_sock` | the session and proxy process ids and the proxy socket; present while the session runs |

When a project is created, the repository is cloned with `--no-hardlinks`,
so the clone shares no files with the repository's object store. HEAD is
detached at the chosen revision, and no branch is created for the project.
The hosts file is seeded with the agent type's default hosts, and the session
is started.

A project is running while its session process is alive, and stopped
otherwise.

Erasing a project deletes its directory. Two kinds of work can be lost by
erasing: uncommitted changes in the clone, and commits reachable from HEAD
that are on no branch of the repository. Both are listed on the erase
confirmation screen.

### Agent sessions and the sandbox

An agent session is the agent process of one project. The project's agent
type, which is fixed at creation, defines the command that the session runs
and everything else that is specific to one agent; see "Agent types".
Resuming a session continues its previous conversation. Sessions are detached
from HTTP requests and ssh connections, and run until they are stopped or the
process exits.

Each session runs in a bubblewrap sandbox:

- The sandbox contains only the paths listed under "Agent session sandbox",
  and of those only the clone and the agent type's state are writable. The
  repository is read-only inside the sandbox, so pushing a project's work to
  it is done outside the sandbox, by sync.
- The sandbox has its own user, process and network namespaces. The network
  namespace contains only loopback. Port 3128 on loopback is bridged to the
  project's proxy socket and set as `HTTP_PROXY` and `HTTPS_PROXY`, which is
  the only network route out of the sandbox.

A session can exit without being stopped, for example after a crash or when
its credentials expire. For such a project, the watch screen contains the
last lines of the session log, and a link to agent login when that log
contains one of the type's expired-credential fragments.

### Proxy and hosts files

Each running session has a proxy, which runs outside the sandbox. The proxy
accepts CONNECT tunnels to port 443 and forwarded HTTP requests, and allows
or denies each one by hostname, according to the hosts files.

A hosts file contains one rule per line:

```
# comment
- ads.example.com
+ api.example.com
+ *.github.com
```

- `+ pattern` allows and `- pattern` denies.
- A pattern is a lowercase hostname, optionally prefixed with `*.`. A `*.`
  pattern matches subdomains but not the name itself: `*.github.com`
  matches `api.github.com` and not `github.com`.
- Blank lines and lines starting with `#` are ignored.
- All deny lines must come before all allow lines, and a pattern may appear
  only once. A host that matches both an allow and a deny rule is denied.

A malformed hosts file is never changed automatically. While a hosts file is
malformed, a session cannot start, and single-rule writes to that file fail.
In a running session, the malformed lines of a file allow nothing, and its
valid lines still apply.

There are two hosts files:

- the project's own, `~/<repo>.git/nacre/<proj>/hosts`;
- the user-wide file, `~/.nacre/hosts`, which applies to every project and
  may be absent.

The project file is consulted first. The user-wide file is consulted only
for hosts that no rule in the project file matches, so a project rule always
takes precedence over a user-wide rule. Both files are read again for every
connection, so changes apply to running sessions immediately.

A request to a host that neither file decides is parked: the connection is
held open for up to 300 seconds and the host is added to `pending/`. A
decision written to either file releases the parked connection. After 300
seconds the request fails with 403, and the pending entry remains, so that a
later decision applies to the next attempt.

A pending host is decided in one of these ways:

| Decision | Rule written |
|---|---|
| allow | `+ host` |
| deny | `- host` |
| wildcard | `+ *.parent`, where `parent` is the host without its first label; for a host with two labels, `parent` is the host itself, and `+ host` is written as well |
| skip | none; the pending entry is removed, and the next request to the host is parked again |

Allow, deny and wildcard can each be written to the project file or to the
user-wide file.

There are two ways to change a hosts file:

- Replacing the whole file. The text is stored as written, including
  comments and blank lines, once it passes validation.
- Writing a single rule. Any existing rule for the same pattern is replaced,
  and the file is rewritten in canonical order, deny lines first, without
  comments. The decisions made in watch use this method.

Every write to a hosts file removes the pending entries that the file now
decides: those of the project for the project's file, and those of every
project for the user-wide file.

The proxy writes one line per decision to the proxy log, with a timestamp, the
verdict (`allow`, `deny`, `park` or `unreachable`), the host and port, and the
file that decided it. On the watch screen, these lines from the start of the
current session are aggregated into one row per host and port, newest
attempt first, with the time of the last attempt, its verdict, the deciding
file and the number of decisions.

### Agent authentication

Credentials belong to an agent type, and all projects of that type share
them. They are kept in the type's state, which every session of the type has
writable access to.

A login runs the type's login command in a sandbox, as required under "Agent
session sandbox". The command prints a URL, which is opened in a browser, and
then reads a code from standard input.

Valid credentials are refreshed in place. Expired credentials cause sessions
to exit with an authentication error. After a new login, running sessions
use the new credentials, and sessions that exited must be resumed.

Over HTTP, a login is a login attempt resource that holds the running login
process between requests. Unfinished attempts are killed after a fixed
timeout. Login attempts, and the sign-ins and challenges described under
"Signing in", are the only state that the server keeps between requests
outside the repositories, projects, hosts files and passkeys.

### Agent types

An agent type defines the commands that start and resume a session, the login
command, the program files, the default hosts, the hosts its login needs, the
writable state paths, environment variables set in the sandbox, and log
fragments that indicate expired credentials.

`claude` is the only agent type, and the default:

| Property | `claude` |
|---|---|
| session command | `claude remote-control --name <repo>/<proj>`, which is operated from claude.ai or the Claude app |
| resume command | the session command with `--continue` |
| default hosts | `api.anthropic.com` |
| state | `~/.claude` and `~/.claude.json` |
| credential | a claude.ai login, stored under `~/.claude`; `claude remote-control` accepts neither `ANTHROPIC_API_KEY` nor a token from `claude setup-token` |
| login command | `claude auth login --claudeai`, with `--email` set to the address of the previous login when one is recorded in `~/.claude.json` |

### Sync

Sync lands a project's own commits on a commit, and pushes the result to one
branch of the repository. A project's own commits are `<base>..HEAD`: every
commit reachable from HEAD but not from the base, or every commit reachable
from HEAD when the project has no base.

A sync takes four choices:

- `branch`: the branch to push to, existing or new. Tags and other refs
  cannot be pushed to.
- `commits`: whether to `keep` the commits separate or `squash` them into
  one. The same commits are landed either way.
- `onto`: the commit to land them on, as a full hash, or `none` for a result
  that has no parent.
- `force`: whether a push that is not a fast-forward is allowed.

It works from the HEAD recorded when it starts (the `head` parameter). Later
commits and uncommitted changes are not pushed, and stay in the clone.

The commits are landed with:

```
git rebase --onto <onto> <upstream> <head>
```

- `<upstream>` is the base. It is `onto` instead when there is no base, or
  when the base is in `onto`'s history or no longer in `head`'s, so that
  commits which `onto` already has are not landed again.
- With `keep`, the rebase is skipped when `<upstream>` is `onto` and is in
  `head`'s history. `head` itself is then pushed, including any merges.
- With `squash`, `<head>` is replaced by a single commit with `head`'s tree
  and authorship, whose parent is the merge base of `<upstream>` and `head`,
  if they have one.
- A rebase cannot land commits on `none`. `keep` instead recreates
  `<base>..<head>` unchanged except that parents outside that range are
  dropped, so the oldest commit contains the whole tree. `squash` makes a
  single commit with `head`'s tree and no parent.

The rebase runs in a temporary checkout of the repository, so it does not
affect the clone or a running session. If it conflicts, nothing is pushed, and
the commits have to be rebased in the session, which can fetch the branch
itself because the repository is readable in the sandbox.

The push is leased to the state of the branch shown when the target was
chosen (the `lease` parameter): its tip, or `none` for a new branch. It fails
if the branch has changed since, so commits pushed in the meantime are never
discarded.

After the push, the project continues from what was pushed: the clone's HEAD
is moved to the pushed commit, unless that is `head` itself, and the base
becomes `onto`. When the pushed commit has a different tree from `head`, the
session is stopped before the push, so that files do not change while the
agent works, and stays stopped until it is resumed. If HEAD cannot be moved,
because commits were made after `head` or uncommitted changes would be
overwritten, the push is kept, the base is not changed, and the outcome
message states that HEAD was not moved.

### Diff

A diff compares an old revision, which is the base or one of the project's own
commits, with either the clone's files or a newer revision. A diff with the
clone's files includes uncommitted changes and untracked files, but not
ignored files.

A diff with the clone's files uses the repository's git directory and treats
the clone as plain files, in the sandbox required under "Agent session
sandbox":

```
git --git-dir=~/<repo>.git --work-tree=<clone> \
    diff --text --ignore-submodules=dirty <revision>
```

- The index is a temporary one, filled from HEAD, to which untracked files
  are added as intent-to-add entries. Adding them can write an object, so new
  objects go to a temporary directory. The clone's own `.git` is neither
  read nor modified, so a diff can be taken while the session runs.
- `--text` prevents a `.gitattributes` file from hiding a change by marking a
  file as binary. A file whose diff contains NUL bytes is shown as binary.
- `--ignore-submodules=dirty` prevents git from running in repositories
  nested inside the clone. Uncommitted changes inside them are therefore
  not included.

A project's uncommitted changes, wherever this document refers to them, are
the files that this comparison lists between HEAD and the clone's files. For a
project with no commits, the empty tree takes the place of HEAD.

### Screens

The HTTP interface has two kinds of resources:

- Data resources: repositories, projects, sessions, hosts files and rules,
  pending hosts, login attempts, logs. Where a data resource can be written,
  GET returns the representation that PUT accepts.
- Screens: HTML pages that present a choice, such as the steps of a sync or
  of a diff.

A screen that is one step of a sequence takes the answers to the previous
steps as query parameters, and presents the first question its parameters do
not answer. A step with only one possible answer is answered with a 303
redirect that adds the parameter. Answers are names and full commit hashes,
never list positions, because the order of lists changes; a URL therefore
shows the same choices when it is loaded again.

Each screen has three kinds of option:

- The default: the option a blank answer takes in the terminal menus. It is
  the primary button, shown above any list, so it is available on every page
  of a paged list. It is a link or form that carries the actual value, so the
  URL records what was chosen.
- Alternates: every other option. For a free-text question, the alternate is
  a field prefilled with the default.
- Cancel: a link to the previous step, which is usually the same URL without
  its last parameter. Steps that were answered by a redirect are skipped.

On a confirmation that discards work, such as a force-push or erasing a
project with work at risk, cancel is the primary button.

HTML forms can only send GET and POST, so writes from a browser are sent by
a script included in every page, using `fetch`. On a 303 response the browser
goes to the new location; on a 204 response the current page is reloaded; on
a 4xx response the returned page is displayed, which is the screen with the
error and the values that were entered.

### Access and security

The server has one user, its owner, who uses it from ordinary browsers. A
request that the server accepts can change every repository, project, hosts
file and agent login, so three sets of requirements limit what can make one:
those on the agent session sandbox, those on signing in, and those on the
HTTP server's requests and responses.

The server is configured with its origin, such as
`https://nacre.example.com`, which must be HTTPS. The requirements hold even
if anyone can connect to the server; which networks can reach it is left to
its deployment.

#### Agent session sandbox

An agent controls everything it can write: its clone, including `.git`, its
agent type's state, and its session's output. It also chooses the hosts it
requests through its proxy. None of these may give it access beyond its clone
and what its hosts files allow.

1. The sandbox contains only these paths:

   | Path | Access |
   |---|---|
   | system directories, such as `/usr` and `/etc` | read-only |
   | the agent type's program files | read-only |
   | the project's repository, with its `nacre/` directory hidden | read-only |
   | the clone | writable |
   | the agent type's state | writable |
   | the project's proxy socket, at a fixed path | connect |
   | `/tmp` and `/run` | new and empty |
   | `/dev` and `/proc` | the sandbox's own |

   Everything else is absent, including other repositories, other projects,
   and the server's configuration, passkeys, keys and sockets; the server
   keeps these outside the paths above. Absent is required, not read-only:
   a read-only mount does not stop a process from connecting to a socket on
   it, so another project's proxy socket, or the server's, would otherwise
   be reachable.

   The commits of the repository's other projects are an exception. Once the
   server has fetched them into the repository, as described in item 4, every
   sandbox that contains the repository can read them.

2. The session's environment contains only `HOME`, `PATH`, the proxy
   variables and the agent type's variables. Nothing is inherited from the
   server, whose environment can hold credentials.

3. The proxy connects only to globally reachable addresses other than the
   nacre host's own. The proxy runs on the host, so it could otherwise reach
   services that accept connections only from the host or from a private
   network that the host is on. A hosts file does not prevent this, because
   it allows names, and an allowed name can resolve to any address,
   including when a third party controls its DNS. The server itself does not
   depend on this rule, because an agent that reaches it is not signed in.

   For CONNECT tunnels and forwarded HTTP requests alike, the proxy resolves
   the name once, and connects to a resolved address only if it is globally
   reachable, according to the IANA special-purpose address registries, and
   is not one of the nacre host's own addresses. This excludes loopback,
   private, link-local and shared (`100.64.0.0/10`) addresses, and
   `0.0.0.0`, which connects to the host itself; an IPv4-mapped IPv6
   address is checked as IPv4. When no address passes, the proxy refuses
   the request and logs why. The hosts file format has no way to allow a
   private address, so a project that needs one would require an extension
   of the format.

4. Nothing an agent can write is run as configuration or code outside a
   sandbox. The clone has its own `.git`, so an agent can write its
   configuration and hooks, and git runs the commands they name, even for
   `git status`. An agent's programs can do the same with settings
   in the agent type's state, so:

   - Once a project is created, its clone's own `.git` is used only to
     fetch the project's HEAD into the repository, and to move HEAD after a
     sync. The fetch is:

     ```
     git -C ~/<repo>.git fetch --upload-pack=<sandboxed git-upload-pack> \
         <clone> +HEAD:refs/nacre/<proj>
     ```

     The only command this runs in the clone is `git upload-pack`, which
     avoids the clone's dangerous options and hooks, and it runs in a sandbox
     as well. The ref is deleted when the project is erased. Moving HEAD runs
     in a sandbox with the clone writable.
   - Everything else about a project is read after this fetch, with the
     repository's configuration, which agents cannot write. The commit log,
     diffs between revisions, the erase check's count of commits on no
     branch, and sync use only the repository. Uncommitted changes are found
     by comparing the clone, as plain files, with a revision, as described
     under "Diff". An agent's git settings therefore cannot change what is
     reviewed.
   - That comparison runs in a sandbox with no network, and with the
     repository and the clone read-only. Git can also run commands named
     by a repository nested inside the clone, which the options under
     "Diff" prevent; the sandbox contains any case that they miss.
   - An agent type's login runs in a sandbox like a session's, whose proxy
     allows only the hosts the login needs.

All sessions of an agent type share its state, so settings that one agent
writes there, such as hooks, run in every other session of that type, under
that session's hosts files. Keeping projects apart would need
state per project, which this design does not include.

#### Signing in

The owner signs in with a passkey (WebAuthn). The server has no other form
of authentication, so clients other than browsers cannot use it.

Passkeys are managed only out of band, through a secure channel that
authenticates the owner without a sign-in:

| Operation | Effect |
|---|---|
| add a passkey, with a label | gives the owner a registration code, with which one passkey can be registered at `/passkeys` under the label within ten minutes |
| list passkeys | gives the labels of the registered passkeys |
| remove a passkey, by label | removes the passkey, which ends the sign-ins made with it |

A sign-in alone therefore cannot be used to add a passkey, and the owner can
regain access after losing every passkey.

A registration code has at least 80 random bits. The code and the public keys
of the registered passkeys are stored under `~/.nacre/`, which no sandbox
contains, and are read again for every request that depends on them.

Registering a passkey and signing in with one both answer a random challenge
from the server. The server accepts an answer only if:

- it issued the challenge within the last five minutes, and the challenge
  has not been answered before;
- the answer was made for the server's origin, with the origin's hostname as
  the relying party ID;
- the device verified its user, for example by fingerprint or PIN, because
  the passkey is the only factor;
- for a sign-in, the signature is by a registered passkey.

A sign-in is a random token of 256 bits, which the browser holds in a cookie
and the server holds in memory. It ends after 24 hours, when the owner signs
out, when its passkey is removed, and when the server restarts.

Requests to `/login`, where an agent login is started, require a sign-in that
is less than five minutes old; requests to `/login/{id}` do not. An agent
login decides which account operates every session of the agent type, so
completing one with another account hands over the sessions and everything
they can read.

Anything that controls a signed-in browser has the owner's access, such as a
browser extension with access to all sites, or a program that runs as the
same user on that device.

#### HTTP requests and responses

Every request must meet these requirements:

1. It carries the cookie of a current sign-in. It is rejected with 401
   otherwise, before anything else about it is examined, so the response
   does not reveal which repositories and projects exist. For a request that
   accepts HTML, the response is the sign-in page, whose button signs in and
   then loads the current URL again.

   The requests that need no sign-in are GET for the server's script and
   style files, `POST /signin`, and GET and POST for `/passkeys`.

   The cookie is `SameSite=Strict`, so a browser leaves it out of every
   request that another site causes. Pages from other sites therefore cannot
   load the server's URLs or send writes, and a link on another site opens
   the sign-in page. That page also has a link to the current URL, which
   opens the screen without another sign-in if the browser has one.

2. If it is a PUT, DELETE or POST, its `Origin` header is the server's
   origin. It is rejected with 403 otherwise. `SameSite` does not cover
   sibling subdomains, which count as the same site.

Every response carries these headers:

| Header | Value | Effect |
|---|---|---|
| `Content-Security-Policy` | `default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; connect-src 'self'; form-action 'self'; base-uri 'none'; frame-ancestors 'none'` | no page from another site can frame a screen, where a click would send a same-origin write; no script runs except the server's script file |
| `X-Content-Type-Options` | `nosniff` | a `text/plain` response, such as a log or a raw diff, is never read as HTML |
| `Cross-Origin-Resource-Policy` | `same-origin` | pages from other sites cannot embed responses |
| `Cross-Origin-Opener-Policy` | `same-origin` | a page from another site that opens a screen gets no handle on its window |
| `Strict-Transport-Security` | `max-age=31536000` | the browser connects only over HTTPS, and a certificate error cannot be clicked through |
| `Referrer-Policy` | `no-referrer` | URLs, which contain names, commit hashes and login attempt ids, are not sent to linked sites |
| `Cache-Control` | `no-store` | diffs and logs are not kept in the browser's cache |

Responses whose representation depends on `Accept` also carry
`Vary: Accept`. The server sets two cookies, one for the sign-in and one that
carries the outcome of a write. Their names start with `__Host-`, so that no
other site, including a sibling subdomain, can set them, and they are
`Secure`, `HttpOnly` and `SameSite=Strict`.

Much of what the server shows was written by an agent: commit messages and
author names, file names and contents, session output, and the URLs in
pending entries. A script that runs in the server's origin has full control,
so:

- every value is escaped for where it is placed, such as element text, an
  attribute or a form field;
- text written by an agent is never turned into a link;
- the script that sends writes is a separate file, and no page contains
  inline script, which the `Content-Security-Policy` enforces.

## Resources

| Resource | URL | Kind | Methods |
|---|---|---|---|
| Main menu | `/` | screen | GET |
| Sign-in | `/signin` | data | POST, DELETE |
| Passkey registration | `/passkeys` | screen | GET, POST |
| Repository list | `/repos` | screen | GET |
| Repository | `/repos/{repo}` | data, screen | GET, PUT |
| Branch history | `/repos/{repo}/branches/{branch}` | data, screen | GET |
| Project | `/repos/{repo}/projects/{proj}` | data, screen | GET, PUT, DELETE |
| Session | `P/session` | data | GET, PUT, DELETE |
| Watch | `P/watch` | screen | GET |
| Pending host | `P/pending/{host}` | data | DELETE |
| Project hosts file | `P/hosts` | data | GET, PUT |
| Project host rule | `P/hosts/{pattern}` | data | GET, PUT |
| User-wide hosts file | `/hosts` | data | GET, PUT |
| User-wide host rule | `/hosts/{pattern}` | data | GET, PUT |
| Erase confirmation | `P/erase` | screen | GET |
| Commit log | `P/commits` | data | GET |
| Session log | `P/session.log` | data | GET |
| Proxy log | `P/proxy.log` | data | GET |
| Sync | `P/sync` | screen | GET, POST |
| Diff | `P/diff` | screen, data | GET |
| Agent login | `/login` | screen | GET, POST |
| Login attempt | `/login/{id}` | data, screen | GET, POST, DELETE |

## Operations

### Conventions

Methods:

- GET does not change state, except for `refs/nacre/<proj>`, the
  repository's copy of a project's HEAD: the project screen, the commit log,
  the diff and sync screens and the erase confirmation fetch the project's
  HEAD into it first, as required under "Agent session sandbox".
- PUT is used where the URL is known to the client and the request sets the
  complete state at that URL. Repeating a PUT has no further effect.
- DELETE is used where a resource is removed.
- POST is used for login attempts, where the server assigns the identifier;
  for sync, which builds commits on the server and changes both a branch and
  the project's HEAD; and for signing in and registering a passkey, which use
  up a challenge.

Request headers and bodies:

- Every request must meet the requirements under "HTTP requests and
  responses".
- Bodies with named fields use `application/x-www-form-urlencoded`. Hosts
  files and rule verdicts use `text/plain; charset=utf-8`. Any other
  `Content-Type` is rejected with 415.
- A field that is missing or empty takes the default that a blank answer
  takes in the terminal menus. An unknown field is rejected with 422.

Responses:

- A successful write returns 303 with the location of the next screen, or
  204 when the current screen is to be reloaded.
- An error response is HTML when the request's `Accept` header includes
  `text/html`, and plain text with one line per problem otherwise.
- The outcome of a write, such as "pushed 3 commits to branch x", is shown
  once on the next screen; it is carried by a short-lived cookie.

Validation of values from URLs and bodies:

| Value | Rule |
|---|---|
| repository and project names | letters, digits, `.`, `_`, `-`; not starting with `.` |
| branch names | accepted by `git check-ref-format --branch` |
| revisions | 40 hexadecimal characters, naming a commit |
| host patterns | a lowercase hostname, optionally prefixed with `*.` |

ETags:

| Resource | ETag computed from |
|---|---|
| hosts files | the file's bytes; a missing file has the ETag of an empty file |
| projects | HEAD, the list of uncommitted changes, with the kind of each change, and whether the session is running |

Paging: the lists drawn from git history (revisions, diff revisions, the
commit log) take a `skip=N` parameter and return 50 rows per request.

### Status codes

| Code | Meaning |
|---|---|
| 200 | a screen, or the representation of a data resource |
| 204 | the write succeeded; the current screen is reloaded |
| 303 | the write succeeded, or a screen step was answered automatically; the `Location` header gives the next screen |
| 401 | the request has no current sign-in, or, for `/login`, one that is not recent enough; for a request that accepts HTML, the response is the sign-in page |
| 403 | a write from another origin, an answer to a passkey challenge that the server does not accept, or a registration code that is wrong, used or expired |
| 404 | the repository, branch, project, rule, pending host or login attempt in the URL does not exist, or the session is stopped (`GET P/session`) |
| 409 | the request conflicts with the current state: a name already in use, a refused push, a sync whose commits conflict with `onto`, a sync `head` no longer in HEAD's history, a malformed hosts file that blocks the operation, or a login attempt that has already finished |
| 412 | the `If-Match` value does not match the current ETag; the response shows the current state |
| 415 | the `Content-Type` is not the one the operation accepts |
| 422 | a value fails validation, a form field is unknown, or a hosts file does not parse |
| 428 | the operation requires `If-Match` and the request has none |

409 indicates that the request cannot succeed until the state changes. 412
indicates that the request was based on an earlier state.

### `/`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | | main menu: projects (`/repos`, default), user-wide hosts (`/hosts`), agent login (`/login`), and a new-repository form with a name field, which has no default, and a default-branch field, prefilled with `main`; the form sends `PUT /repos/{name}`; and a sign-out button, which sends `DELETE /signin` | 200 |

### `/signin`

| Method | Request | Effect | Responses |
|---|---|---|---|
| POST | form body: `credential`, `client-data`, `authenticator-data`, `signature`, in base64url | signs in; a sign-in that the browser already has is replaced | 204 with the sign-in cookie; 403 |
| DELETE | | ends the sign-in | 303 to `/` |

The sign-in page has no URL of its own. For requests that accept HTML, it is
the body of every 401 response, and of the 403 response to `POST /signin`,
where it also shows the error. Each time, it contains a new challenge.

### `/passkeys`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | | registration page: a field for the registration code, and a button that creates the passkey; it contains a new challenge | 200 |
| POST | form body: `code`; `client-data` and `attestation`, in base64url | registers the passkey under the code's label, and uses up the code | 303 to `/`; 403 |

### `/repos`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | | list of repositories, each with its number of running and total projects, in the order described under Repositories; the first is the default | 200 |

### `/repos/{repo}`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | | repository screen: the projects with their state, each branch with a link to its history, and a new-project form (below); the default is the running project whose session or proxy log changed most recently, or the form's button when none is running | 200; 404 |
| PUT | form body: `branch` (default `main`) | runs `git init --bare` with `branch` as the default branch | 303 to `/repos/{repo}`; 409 if the repository exists; 422 for an invalid name or branch |

Example:

```http
PUT /repos/widgets
Content-Type: application/x-www-form-urlencoded

branch=main
```

The new-project form sends `PUT P`. Its fields:

| Field | Values | Default |
|---|---|---|
| name | a project name | `projN`, with the first unused N counting up from the number of projects plus one |
| rev | the tips of the repository's branches, default branch first; absent for a repository with no commits | the default branch's tip |
| type | the agent types; absent when there is only one | the type of the repository's newest project, or the default agent type |

### `/repos/{repo}/branches/{branch}`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | query: `skip` | the branch's first-parent history, newest first, 50 per page; as `text/plain`, one line per commit with its hash and subject; as HTML, a name field at the top, prefilled as in the new-project form, and on each row a button that sends `PUT P` with that row's revision | 200; 404 |

Branch names can contain `/`, so `{branch}` is the rest of the path.

### `/repos/{repo}/projects/{proj}` (`P`)

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | | project screen: state, and the operations valid in it (running: watch, stop; stopped: resume, erase; either: sync, diff, commits, hosts, session log, proxy log); response carries the project's ETag | 200; 404 |
| PUT | form body: `rev`, `type` | creates the project as described under Projects, and starts the session | 303 to `P/watch`; 404 if the repository does not exist; 409 if the project exists; 422 for an invalid name, a `rev` that is not a commit in the repository, or an unknown type |
| DELETE | header: `If-Match` with the project's ETag | stops the session if it is running, then deletes the project's directory | 303 to `R`; 404; 412, with the erase confirmation for the current state; 428 |

PUT fields:

- `rev`: the full hash of any commit in the repository. If missing, the tip
  of the repository's default branch. Must be missing for a repository with
  no commits.
- `type`: the agent type. If missing, the type of the repository's newest
  project, or the default agent type if it has none.

Example:

```http
PUT /repos/widgets/projects/proj3
Content-Type: application/x-www-form-urlencoded

rev=3f2a9c0d4e5b6a7f8091a2b3c4d5e6f708192a3b&type=claude
```

### `P/session`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | | session state | 200 with body `running`; 404 when stopped |
| PUT | no body | resumes the session if it is not running | 303 to `P/watch`, also when it was already running; 409 if the project's or the user-wide hosts file is malformed, naming the file |
| DELETE | | stops the session and its proxy if they are running | 303 to `P` |

### `P/watch`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | | decision table for the current session; each pending host with buttons for allow, deny and wildcard (each for the project or user-wide) and skip, the default; the page reloads every few seconds; for a session that exited without being stopped, the last lines of the session log, a resume button, and a login link when that log indicates expired credentials | 200; 404 |

The watch buttons send these requests:

| Button | Request |
|---|---|
| allow | `PUT P/hosts/{host}`, body `allow` |
| deny | `PUT P/hosts/{host}`, body `deny` |
| wildcard (labelled with the actual pattern) | `PUT P/hosts/*.parent`, body `allow`; for a host with two labels, also `PUT P/hosts/{host}`, body `allow` |
| user-wide allow, deny, wildcard | the same requests under `/hosts/` |
| skip | `DELETE P/pending/{host}` |

### `P/pending/{host}`

| Method | Request | Effect | Responses |
|---|---|---|---|
| DELETE | | removes the host's pending entry; the next request to the host is parked again | 204; 404 if there is no such entry |

### `P/hosts` and `/hosts`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | | with `Accept: text/plain`, the file as `text/plain`; with `Accept: text/html`, an editor page containing the file; for `P/hosts`, the editor page also shows the user-wide rules and the undecided pending hosts, read-only; both carry the file's ETag | 200, empty when the file does not exist |
| PUT | body: the whole file, `text/plain`; header: `If-Match` | validates the text and replaces the file | 204 with the new ETag; 412 if the file has changed; 415; 422 with the parse errors; 428 |

PUT body handling:

- The text is stored as sent, including comments, blank lines and line
  order.
- CRLF line endings are converted to LF, and a final newline is added if
  missing.
- An empty body is an empty policy, under which every host is parked.
- Parse errors are returned one per line, for example
  `line 3: deny lines must come before allow lines: - foo.com`.

Example:

```http
PUT /repos/widgets/projects/proj3/hosts
Content-Type: text/plain; charset=utf-8
If-Match: "9c1d4e2a7b3f0d58"

# nacre host policy
- ads.example.com
+ api.example.com
+ *.github.com
```

### `P/hosts/{pattern}` and `/hosts/{pattern}`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | | the rule for the pattern | 200 with body `allow` or `deny`; 404 if the file has no rule for the pattern |
| PUT | body: `allow` or `deny`, `text/plain`; surrounding whitespace is ignored | writes the rule, replacing any rule for the same pattern; rewrites the file in canonical order without comments; removes the pending entries the file now decides | 204; 409 if the file is malformed; 415; 422 for an invalid pattern or body |

`{pattern}` is percent-encoded in the path where needed; `*` needs no
encoding. No `If-Match` is required, because the rule is written by a locked
read-modify-write of the file. The write changes the file's ETag, so an
editor page loaded earlier receives 412 on its next save.

Example:

```http
PUT /hosts/*.github.com
Content-Type: text/plain; charset=utf-8

allow
```

### `P/erase`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | | confirmation listing the work at risk (uncommitted changes, and the number of commits not in the repository); the button is labelled "stop and erase" when the session is running, and sends `DELETE P` with the project's ETag; the default is erase when nothing is at risk, and cancel otherwise | 200; 404 |

### `P/commits`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | query: `skip` | `git log <base>..HEAD`, followed by the base; `git log HEAD` when there is no base | 200; 404 |

### `P/session.log` and `P/proxy.log`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | query: `tail=N` | the log as `text/plain`; with `tail`, the last N lines | 200; 404 |

### `P/sync`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | query: `head`, `branch`, `lease`, `commits`, `onto` | fetches the project's HEAD into `refs/nacre/<proj>`, then shows one step of a sync, chosen by the parameters present (below) | 200; 303; 404; 409 if a new branch name is in use; 422 |
| POST | query: as the confirmation step; form body: `message`, `force` | performs the sync (below) | 303 to `P`, with the outcome and a link to `P/erase`; 409 if the branch changed, the push is not a fast-forward and `force` is not `yes`, the commits conflict with `onto`, or `head` is no longer in HEAD's history; 422 for invalid parameters or an option not offered in the current state |

| Parameters present | Step | Default |
|---|---|---|
| none | 303 adding `head` (the current HEAD); for a project with no commits, a page stating that there is nothing to sync | |
| `head` | target: each branch, default branch first, labelled "up to date" when its tip is `head`, "N commits behind" when its tip is in `head`'s history, or "N commits not in the project", as a link adding `branch=b&lease=<tip>`; and a new-branch name field, prefilled with the project's name, or with the default branch when the repository has no branches, which adds `branch=<name>&lease=none` | the first branch labelled "N commits behind", otherwise a new branch |
| `head`, `branch`, `lease` | commits: `keep`, when there are commits to land, and `squash` | `keep`, otherwise `squash` |
| `head`, `branch`, `lease`, `commits` | onto: the target branch's tip, the base, the tips of the other branches, `none`, and a field for the hash of any other commit, leaving out commits that contain `head`, which leave nothing to land; a commit is shown with its subject, the branches it is the tip of and whether it is the base; each option is labelled with the number of commits it lands, and "fast-forward", "force-push, discards N commits", "new branch" or "up to date" | the target branch's tip, otherwise the base, otherwise `none` |
| `head`, `branch`, `lease`, `commits`, `onto` | confirmation: the choices, the commits to be landed, the target branch and the kind of push; a message field for `squash`; for `keep` onto `none`, that the oldest commit will contain the whole tree; for a force-push, the number of commits discarded, and a button that sends `force=yes`; when the sync will stop the session, a statement of that, and a button labelled "stop and push"; for a rebase that conflicts, the conflicting files and no push button | push; cancel for a force-push or a conflict |

The confirmation step finds conflicts by running the same rebase as the POST,
with new objects written to a temporary directory.

An invalid new branch name returns 422, and a name in use returns 409; both
show the target step again with the typed name. Each step states whether the
clone has uncommitted changes, which are not pushed. While `head` differs
from the current HEAD, each step shows the number of newer commits that the
sync leaves out, and a link to `P/sync` to start again.

POST body fields:

- `message`: the commit message for `squash`. If missing, the full message of
  `head`.
- `force`: `yes` or `no`. If missing, `no`.

POST performs these steps in order, and stops at the first failure:

1. Fetches the project's HEAD into `refs/nacre/<proj>`, and checks that
   `head` is in its history.
2. Makes the commit to be pushed, as described under "Sync". The temporary
   checkout for the rebase is created from the repository with
   `git worktree add --detach`, and removed afterwards.
3. Checks that the push is a fast-forward or creates a branch, or that
   `force` is `yes`.
4. If the commit to be pushed has a different tree from `head`, and HEAD is
   still `head`, stops the session and its proxy if they are running.
5. Pushes the commit from the repository to itself, so that the repository's
   receive hooks run:

   ```
   git -C ~/<repo>.git push --force-with-lease=refs/heads/<branch>:<lease> \
       . <commit>:refs/heads/<branch>
   ```

   where `none` is an empty lease value, requiring that the branch does not
   exist.
6. If the pushed commit is not `head`, in a sandbox with the clone writable,
   fetches the repository's branches into the clone, checks that HEAD is
   still `head`, updates the files that differ with
   `git read-tree -m -u <head> <new>`, and moves HEAD to the pushed commit
   with `git update-ref HEAD <new> <head>`.
7. Sets the project's `base_sha` file to `onto`, or empties it when `onto` is
   `none`.

### `P/diff`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | query: `from`, `to`, `skip`, `raw` | one step of a diff, chosen by the parameters present (below) | 200; 404; 422 if a revision is not a commit |

| Parameters present | Step | Default |
|---|---|---|
| none | old revision: the project's own commits, newest first, followed by the base; HEAD and the base are marked | the base, or the last commit listed when there is no base |
| `from` | new end: the clone's files, or a revision newer than `from` | the clone's files (`to=clone`) |
| `from`, `to` | the diff as HTML, or as `text/plain` with `raw` | |

A diff with `to=clone` is computed again on each request. A diff between
two revisions does not change.

### `/login`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | query: `type` | without `type`, a choice of agent type, or a 303 adding `type` when there is only one; with `type`, a page whose button sends `POST /login?type=t` | 200; 303; 401 if the sign-in is not recent enough; 422 for an unknown type |
| POST | query: `type` | starts the type's login command, reads its output up to the URL, and creates a login attempt | 303 to `/login/{id}`; 401 if the sign-in is not recent enough; 422 for an unknown type |

### `/login/{id}`

| Method | Request | Effect | Responses |
|---|---|---|---|
| GET | | while the login command waits: the URL to open, a code field, and a cancel button that sends `DELETE /login/{id}`; after it exits: the result and the command's output | 200; 404 for an unknown or expired attempt |
| POST | form body: `code` | writes the code to the login command's standard input and waits for the command to exit | 303 to `/login/{id}`; 404; 409 if the command has already exited |
| DELETE | | kills the login command and removes the attempt | 303 to `/`; 404 |
