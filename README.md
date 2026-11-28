# epc

A command-line tool for converting epoch timestamps.

## Install with mise

With [mise](https://mise.jdx.dev/) installed, use the public GitHub release directly:

```sh
mise use --global github:dfontana/epc@latest
mise exec -- epc --version
```

For a project-local install, omit `--global`. For a repeatable version, use an
exact pin such as `github:dfontana/epc@0.1.2` instead of `@latest`. Release
binaries are available for Linux x86-64 and ARM64 (glibc) and Apple Silicon macOS.

## Releasing

Pull requests and manual runs test, build and package all three targets without
publishing. A tag push by the repository owner can publish only if the tag is a
stable `vMAJOR.MINOR.PATCH` matching the package version in `Cargo.toml`, and all
three builds succeed.

1. Bump `Cargo.toml`, refresh the `epc` entry in `Cargo.lock` (e.g. with `cargo
   test --all-targets`), and verify with `cargo test --locked --all-targets`.
   Review and land both files on `main` before tagging.
2. From a Git checkout with `origin` pointing at `dfontana/epc`, push a **new
   lightweight tag** at the exact reviewed commit on `main`. Do not pre-create
   a release or move a tag. Restrict updates and deletions of release tags in
   GitHub to protect them while the workflow is publishing.

   ```sh
   git tag v0.1.3 "${REVIEWED_MAIN_SHA:?Set the full reviewed commit SHA}" &&
     git push origin refs/tags/v0.1.3
   ```

3. In GitHub Actions, open the `release` run for that tag push. Check that each
   build and the `publish` job succeeded. On the Releases page, verify that the
   tag points to the reviewed commit and that the release is neither a draft nor
   a prerelease and contains exactly these archives:

   - `epc-x86_64-unknown-linux-gnu.tar.gz`
   - `epc-aarch64-unknown-linux-gnu.tar.gz`
   - `epc-aarch64-apple-darwin.tar.gz`

GitHub exposes the release only after the workflow uploads and verifies all
three assets. Those API calls are not atomic, so a failed run can leave a draft.
Before rerunning, confirm the release is still a draft from the failed run and
that the tag still points to the same commit. Remove **only that draft**,
leaving the tag in place, then rerun the tag-triggered workflow.
The workflow will not overwrite an existing draft or published release. If the
published release is wrong, release a fix with a new version and tag.
