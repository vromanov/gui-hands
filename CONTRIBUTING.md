# Contributing

Thank you for looking. A contribution is under the [Apache License 2.0](LICENSE), the license of the repository, as
its section 5 says. There is no other agreement to sign. Everyone who takes part follows the
[code of conduct](CODE_OF_CONDUCT.md).

For a bug or an idea, open an issue. For a change larger than a fix, open the issue first, so that we agree on what
it has to do.

## Build

You need `coil`, from [rattle-coil](https://github.com/vromanov/rattle-coil), and `rattle-base` and `gui-hands` side by side, as
the [README](README.md#get-started) shows. `crates/crates.paths` names where the other crates are.

```
mkdir out                        # once: coil writes only into a folder that exists
coil exe crates/hands out/hands.exe
coil exe crates/compare out/compare.exe
coil exe crates/bench out/bench.exe
```

## Check the proofs

```
coil all crates                  # the proof of each crate, then its planted bugs
coil trial crates/pictures       # the open goals of the one library with promises, in seconds
```

A passing `coil trial` is a quick look, not a proof.

## Rules

- Say "proved" only after `coil build`, and name the promise. A library that builds can still have a wrong
  contract: only a program that uses it shows that.
- New code is Rattle (`.rt`). Don't add Rust twins of the libraries.
- No path of your computer goes into a file.
- No test moves the person's mouse or types on their keyboard, and no test shows a window.
- A program under test gets an empty folder of its own as `LOCALAPPDATA`. Keep it so.
- A tool stops only the processes that it started.

## Test the tools

What calls Windows has no proof, so try a change on a real program. The scripts of the gallery in
[rattle-gui](https://github.com/vromanov/rattle-gui) are a good test of `hands`:

```
cd ..\rattle-gui
..\gui-hands\out\hands.exe crates\gallery\scripts\button.txt
```

Give each tool a small folder of your own that nothing else changes.

## How a promise is written

`requires` says what the caller has to know, and `ensures` what is true afterwards. The body has to meet them for
every input. Describe the whole answer: a clause that a lazy body also meets says too little. A function with a
loop counts its steps and bounds them in a clause named `fast`. Each new promise gets a planted bug in the crate's
`bugs.toml`: a wrong version of the code that the promise has to refuse.

## The flow

- `main` always builds.
- Work on a short branch named `area/what`, such as `hands/double-click`.
- The first line of a commit is `area: what it does`, in the imperative, at most 72 characters. The body says why.
- A pull request with passing checks is merged by squash, and the branch is deleted.
- Outside contributors work in a fork.

The full check runs on your computer with `coil all`. GitHub gives a free account no branch rules for a private
repository, so while this repository is private the flow is kept by hand. Once it is public, the maintainer turns
the rules on with one command:

```
gh api repos/{owner}/{repo}/rulesets --method POST --input .github/ruleset.json
```

## A pull request needs

- `coil all crates` with the same result as `main`, or better,
- for a new or changed promise, a planted bug that it refuses,
- a run on a real program for a change to a call of Windows,
- a line in [CHANGELOG.md](CHANGELOG.md) under `Unreleased`, if a user notices the change.

## Versions and releases

Versions follow [Semantic Versioning](https://semver.org/), from `0.1.0`. A release has `hands.exe`, `compare.exe` and `bench.exe` and
`SHA256SUMS`. A pull request sets the version and moves the lines of `Unreleased` under it in the changelog, and
after the merge the maintainer tags `main` with `vX.Y.Z`.
