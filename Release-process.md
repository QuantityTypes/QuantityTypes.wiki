- [ ] check that all issues on release page are solved
- [ ] check that the change log is up to date
- [ ] check that all examples are working
- [ ] push pre-release tag `v5.0.0-preview001`
- [ ] test that pre-release packages are working (create simple .NET and .NET projects, install packages)
- [ ] create signed release tag `v5.0.0`


## Git cheat sheet

Create signed tag and push to origin

```bash
git tag -s v5.0.0
git push --tags
```

Configure default signing of commits and tags:

```bash
git config --global commit.gpgSign true
git config --global tag.gpgSign true
```
