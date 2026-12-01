# FreeBSD Ports: Git Worktree and AGit Workflow

This guide describes a three-worktree setup for the FreeBSD `ports`
repository:

-   `ports/` --- the main worktree, used for normal committer work and
    pushes to the official repository.
-   `ports-2026Q4/` --- a separate worktree for the `2026Q4` quarterly
    branch.
-   `ports-review/` --- a review worktree with its own local base
    branch, `review-work`. It can push pull-request updates to the
    Forgejo AGit instance, but should not push to the official
    repository.

The examples assume the repository lives in `~/FreeBSD_repo/`. Adjust
paths if necessary.

## 1. Clone the repository

If the repository has not been cloned yet:

``` sh
mkdir -p ~/FreeBSD_repo
cd ~/FreeBSD_repo

git clone https://git.FreeBSD.org/ports.git ports
cd ports
```

If you already have `~/FreeBSD_repo/ports`, do not clone it again;
continue in that directory.

## 2. Configure the remotes

Configure the remotes once, in the main repository. Remote definitions
and fetch refspecs are shared by all worktrees.

``` sh
cd ~/FreeBSD_repo/ports

# Official FreeBSD repository.
git remote add freebsd https://git.FreeBSD.org/ports.git

# Please do not set official FreeBSD repository push URL yet
##git remote set-url --push freebsd git@gitrepo.freebsd.org:ports.git

# Forgejo test instance used for AGit pull requests.
git remote add review git@ron-dev.freebsd.org:FreeBSD/ports.git

# Fetch pull-request heads into remote-tracking refs such as review/pr/123.
git config --add remote.review.fetch \
    "+refs/pull/*/head:refs/remotes/review/pr/*"

# Tell git-pr to use the review remote.
git config pr.remote review
```

If either remote already exists, inspect it with `git remote -v` and use
`git remote set-url` rather than adding it again.

Fetch both remotes:

``` sh
git fetch freebsd
git fetch review
```

Check the configuration:

``` sh
git remote -v
git config --get-all remote.review.fetch
git config --get pr.remote
```

The `freebsd` remote is the official destination for commits. The
`review` remote is the Forgejo AGit endpoint. The Forgejo instance is a
test instance, so its data may not be permanent.

## 3. Enable per-worktree configuration

The worktrees share most repository configuration by default. To give
`ports/` and `ports-review/` different push URLs, enable Git's
worktree-specific configuration:

``` sh
cd ~/FreeBSD_repo/ports
git config extensions.worktreeConfig true
```

After this, use `git config --worktree` for settings that should differ
between worktrees. Keep the remote URLs, fetch refspecs and `pr.remote`
setting in the shared configuration unless there is a specific reason to
make them worktree-specific.

## 4. Create the worktrees

First make sure the remote-tracking branches are up to date:

``` sh
cd ~/FreeBSD_repo/ports
git fetch freebsd
```

Create the quarterly worktree from the official `2026Q4` branch:

``` sh
git worktree add -b 2026Q4 ../ports-2026Q4 freebsd/2026Q4
```

Create the review worktree at the official `main` tip, using a distinct
local branch named `review-work`:

``` sh
git worktree add -b review-work ../ports-review freebsd/main
```

The resulting layout is:

``` text
~/FreeBSD_repo/
├── ports/              # main
├── ports-2026Q4/       # 2026Q4
└── ports-review/       # review-work
```

The local branch `main` remains checked out in `ports/`. The
`ports-review/` worktree uses `review-work` because Git does not allow
the same local branch to be checked out in two worktrees at the same
time.

Check the worktree list:

``` sh
cd ~/FreeBSD_repo/ports
git worktree list
```

## 5. Install the commit-message hook

Install the FreeBSD `prepare-commit-msg` hook once, from the main
worktree:

``` sh
cd ~/FreeBSD_repo/ports
cp tools/tools/git/hooks/prepare-commit-msg "$(git rev-parse --git-path hooks)/prepare-commit-msg"
chmod +x "$(git rev-parse --git-path hooks)/prepare-commit-msg"
```

The hooks directory is shared by the worktrees, so the hook is available
when committing from `ports/`, `ports-2026Q4/` or `ports-review/`.

## 6. Configure push destinations per worktree

The remotes are shared, but the push URLs can be overridden separately
for each worktree.

### Main worktree: official repository and review instance

``` sh
cd ~/FreeBSD_repo/ports

git config --worktree remote.freebsd.pushurl \
    git@gitrepo.freebsd.org:ports.git

git config --worktree remote.review.pushurl \
    git@ron-dev.freebsd.org:FreeBSD/ports.git
```

### Review worktree: allow AGit pushes, prevent official pushes

``` sh
cd ~/FreeBSD_repo/ports-review

git config --worktree remote.review.pushurl \
    git@ron-dev.freebsd.org:FreeBSD/ports.git

# Use an unsupported transport scheme as a guard against accidental pushes.
git config --worktree remote.freebsd.pushurl \
    disabled://official-freebsd-push-disabled

# Protect against accidentally running git push without explicitly specifying a destination.
# It does not prevent `git push freebsd main`.
git config --worktree push.default nothing


```

The `disabled://` URL is intended to make an accidental push through
`freebsd` fail locally. It is a guardrail, not an access-control
mechanism. Actual permissions are enforced by the remote server and SSH
credentials.

Inspect the effective push URLs from each worktree:

``` sh
# In ports/
cd ~/FreeBSD_repo/ports
git config --worktree --get remote.freebsd.pushurl
git config --worktree --get remote.review.pushurl

# In ports-review/
cd ~/FreeBSD_repo/ports-review
git config --worktree --get remote.freebsd.pushurl
git config --worktree --get remote.review.pushurl
```

## 7. Daily work in the main worktree

Use `ports/` for work intended for the official repository.

Start a new topic branch from the latest official `main`:

``` sh
cd ~/FreeBSD_repo/ports

git fetch freebsd
git switch -c main/my-topic freebsd/main
```

Make changes and commit them:

``` sh
git add category/port
git commit
```

Open or update the AGit pull request:

``` sh
git pr main
```

After review, rebase onto the latest official `main`, update the PR, and
push the reviewed commits to the official repository following the
FreeBSD committer workflow.

Do not run `git pr` from the `main` branch itself. Use a topic branch.

## 8. Daily work in the review worktree

Use `ports-review/` for reviewing or preparing changes for the Forgejo
test instance.

Start a new topic branch from the latest official `main`:

``` sh
cd ~/FreeBSD_repo/ports-review

git fetch freebsd
git switch review-work
git reset --hard freebsd/main

git switch -c my-review-topic freebsd/main
```

Make changes and commit them:

``` sh
git add category/port
git commit
```

Create or update the AGit pull request:

``` sh
git pr main
```

Because `pr.remote` is configured as `review`, `git-pr` uses the Forgejo
remote. The topic branch name is used as the PR topic unless another
topic is explicitly selected.

When finished with the topic branch, return to the review base branch:

``` sh
git switch review-work
```

### Update an existing AGit pull request after review feedback

Keep the topic branch used to create the pull request. To address review
comments, switch back to that same branch in `ports-review`, make the
requested changes, commit them, and push to the same AGit topic:

``` sh
cd ~/FreeBSD_repo/ports-review

# Switch to the branch that was used to create the existing pull request.
git switch my-review-topic

# Make the requested changes.
git add <path>
git commit

# Push the new commit(s) to the existing pull request.
git pr main
```

Use the same topic branch name each time. `git pr main` then updates the
existing pull request instead of creating a new one.

If you have rewritten the pull-request commits with rebase, amend or
squash, update the existing pull request with:

``` sh
git pr main -f
```

Use `-f` only when the commit history has been rewritten. A normal
additional commit does not require it.

Pushing updates the commits in the pull request; it does not update the
pull request title or description. Edit those in the Forgejo web
interface if needed.

To refresh that base branch later:

``` sh
git fetch freebsd
git switch review-work
git reset --hard freebsd/main
```

**Warning:** `git reset --hard` discards uncommitted changes on the
current branch. Use it only when `review-work` is a disposable base
branch and you have no work to preserve there.

## 9. Review someone else's pull request

Fetch the latest PR refs:

``` sh
cd ~/FreeBSD_repo/ports-review
git fetch review
```

Check out a PR in detached mode:

``` sh
git switch --detach review/pr/123
```

Inspect, build and test the code. To return to the review base branch:

``` sh
git switch review-work
```

The fetched `review/pr/*` refs are stored in the shared repository, so
they are also visible from the other worktrees.

## 10. Cherry-pick a reviewed commit into the official worktree

This workflow moves a commit prepared and tested in the review worktree
into the main worktree, signs the resulting commit with GPG, and pushes
it directly to the official repository's `main` branch. It does not
create or update an AGit pull request.

Because worktrees share the same Git object database, the commit created
in `ports-review` is already available in `ports`. There is no need
to push it to a server and fetch it again.

### Prepare and test the change in the review worktree

```sh
cd ~/FreeBSD_repo/ports-review

# Edit, build and test the change.
git add <path>
git commit

# Record the commit hash to cherry-pick.
git log -1 --format=%H
```

### Cherry-pick, sign and push from the official worktree

```sh
cd ~/FreeBSD_repo/ports

# Make sure the local main branch is up to date.
git switch main
git fetch freebsd
git pull --ff-only freebsd main

# Apply the reviewed commit and sign the new commit with GPG.
git cherry-pick -S <commit-hash>

# Verify the signature before publishing.
git verify-commit HEAD

# Push the signed commit to the official repository.
git push freebsd main
```

`cherry-pick` creates a new commit, so its SHA differs from the commit
in `ports-review`. The `-S` option signs this new commit with GPG.
The original commit's signature, if any, is not transferred; the
cherry-picked commit is signed as part of this operation.

If you prefer to sign after cherry-picking, you can instead run
`git commit --amend -S --no-edit` before `git verify-commit HEAD`.
Do not amend after publishing, because that changes the commit hash.

## 11. Useful checks

``` sh
# Show all worktrees and their checked-out branches.
git worktree list

# Show configured remotes.
git remote -v

# Show the current branch (or indicate detached HEAD).
git status -sb

# Show commits in the current branch that are not in review/main.
git log --oneline review/main..HEAD

# Show commits that would be sent relative to the official main.
git log --oneline freebsd/main..HEAD

# Check the PR associated with the current branch.
git pr --status

# List open pull requests.
git pr --list
```

Before publishing a PR, inspect the commits that will be sent. Anything
pushed to the Forgejo review instance is public there.

## 12. Important worktree rules

-   A local branch can be checked out in only one worktree at a time.
-   Worktrees have separate working directories, `HEAD`s and indexes,
    but share the repository's objects and most refs.
-   Remote definitions and fetch refspecs are shared unless deliberately
    moved into worktree-specific configuration.
-   The `--worktree` configuration scope requires
    `extensions.worktreeConfig=true`.
-   A commit created in one worktree is immediately available to the
    others because the object database is shared.
-   Do not delete a worktree directory manually while it is registered.
    Use `git worktree remove <path>` when you want to remove one.
-   The Forgejo instance described here is a test mirror. Follow the
    FreeBSD committer workflow for the final official push; do not use
    the Forgejo merge button.

## Quick reference

  -----------------------------------------------------------------------
  Worktree          Local branch      Intended use      Push destination
  ----------------- ----------------- ----------------- -----------------
  `ports/`          `main` or topic   Main committer    Official FreeBSD
                    branches          workflow          and Forgejo
                                                        review

  `ports-2026Q4/`   `2026Q4`          Quarterly branch  Configure as
                                      work              needed for the
                                                        task

  `ports-review/`   `review-work` or  Review and AGit   Forgejo review
                    PR topic branches PR preparation    only
  -----------------------------------------------------------------------
