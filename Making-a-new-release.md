### With a node script
1. Run `node Misc/release.mjs X.X`
2. `git push --follow-tags`

### Manually
1. Bump `ProjectBaseVersion` in `Directory.Build.props` file
2. Commit it with a message like `Bump version to X.X`
3. Create a signed tag: `git tag -s X.X` (or `-a` if not signed)
4. `git push --follow-tags`

### After

- Wait for CI build and publish a release on GitHub
- Login to SignPath and approve the signing
- Update release with changelog
