# Security

## Report a problem in private

Open the **Security** tab of this repository and choose **Report a vulnerability**. Only the maintainers see the
report. Don't open a public issue for a security problem.

Say what you did, what happened, and which version or commit you used. The maintainer,
[@vromanov](https://github.com/vromanov), answers in the report. Only the newest release, and `main`, get fixes.

## What to know

- The tools start the programs that you name, with your rights. A script of `hands` names a program to start, so
  read a script of someone else before you run it.
- A hidden desktop keeps a window out of sight. It is not a sandbox.
- A downloaded program is not signed. Check it against `SHA256SUMS`.

## What the proofs cover

The build proves the promises that stand in the source of the libraries, for their Linux build. A report that a
proved promise doesn't hold is the most serious kind.

The proofs don't cover:

- anything that a promise doesn't say,
- the `.exe` files: they come from the same source through a compiler step that no theorem covers,
- `driver`, `hands`, `compare` and `bench`, which call Windows and promise nothing,
- Windows. The proofs take for granted that its functions keep the contracts written for them,
- the Rattle compiler's and prover's own correctness, and the hardware.
