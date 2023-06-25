With a node script:
1. Run `node Misc/release.mjs X.X`

Manually:
1. Bump `ProjectBaseVersion` in `Directory.Build.props` file
2. Commit it with a message like `Bump version to X.X`
3. Create a signed tag: `git tag -s X.X` (or `-a` if not signed)
4. `git push --follow-tags`

----

- Wait for CI build and publish a release on GitHub
- Update release with changelog
- Upload nupkg to NuGet
