1. Bump `version` in `appveyor.yml` file
2. Commit it with a message like `Bump version to X.X.X`
3. Create a signed tag: `git tag -s X.X.X -m "Release X.X.X"` (or `-a` if not signed)
4. `git push --follow-tags`
5. Wait for AppVeyor to build and publish a release on GitHub and NuGet
