# Releasing

Published releases are immutable, and version tags cannot be moved or deleted.
Check each step before going on. The title and notes of a release can still be
edited after it is published.

## Prepare

In a pull request:

1. Set the version in `package.json` and `package-lock.json`.
2. Add a Release History entry to `README.md`. It is the summary for the
   release notes.
3. For a new minor or major version, update the supported versions in
   `SECURITY.md`.

## Release

After the pull request is squash merged, replace `X.Y.Z` with the version.

1. Update `main` and confirm the version:

   ```sh
   git switch main && git pull --ff-only
   node -p "require('./package.json').version"
   ```

2. Create a signed tag and push it. This cannot be undone.

   ```sh
   git tag -s X.Y.Z -m "X.Y.Z"
   git push origin X.Y.Z
   ```

3. Create a draft release. The `--notes` text goes above the list of pull
   requests that GitHub generates.

   ```sh
   gh release create X.Y.Z --draft --verify-tag --title "X.Y.Z" \
     --generate-notes --notes "Summary from the README entry."
   ```

4. Read the draft on GitHub, then publish it. Publishing starts the
   `Publish to npm` workflow.

   ```sh
   gh release edit X.Y.Z --draft=false
   ```

5. Confirm the workflow passed and npm has the new version:

   ```sh
   gh run list --workflow publish.yml --limit 1
   npm view text2datauri version --prefer-offline=false --prefer-online
   ```

   The two flags stop `npm view` from answering from its cache.

If the workflow fails after `Publish to npm with provenance` passed, do not
re-run it, because npm rejects a version that already exists. Check npm instead.
