# V3.0

Target date: 30/06/2022

## Todo
- [x] documentation of layers in tools (@sebastian)
- [x] documentation of layers in vss (@daniel)
- [x] first example file for motorbike layer (if accepted - with remarks!)
- [x] wiper PR
- [ ] logo! (Daniel to create PR with logo, try to update documentation with new logo for 3.0)
- [x] tests @danielwilms
- [ ] instantiate PR


## Checklist VSS release
- [ ] Decide on PRs, which should be included
- [ ] Decide on version (breaking changes introduced?)
- [ ] Update tools on main repository
- [ ] Update VERSION file in master branch
- [ ] Update default version in spec
- [ ] Update version in html documentation
- [ ] Branch off to release branch
- [ ] Create log history since last release
- [ ] Draft release notes
- [ ] Create serialised files
- [ ] Create version tag
- [ ] Publish in github, incl. files, documentation, release notes & history 

Erik and Daniel and Adnan to discuss wed 17.00 CET

# V2.2

## Checklist VSS release
- [x] Decide on PRs, which should be included
- [x] Decide on version (breaking changes introduced?)
- [x] Update tools on main repository
- [x] Update VERSION file in master branch
- [x] Update default version in spec
- [x] Update version in html documentation
- [x] Branch off to release branch
- [x] Create log history since last release
- [x] Draft release notes
- [x] Create serialised files
- [x] Create version tag
- [x] Publish in github, incl. files, documentation, release notes & history 


# Instructions on how to create a release

- Decide on PRs, which should be included
- Decide on version (breaking changes introduced?)
- Update tools on main repository

```
git submodule update --init
cd vss-tools
git remote add upstream https://github.com/GENIVI/vss-tools.git
git checkout upstream/master
git add vss-tools
git commit
```

- Update VERSION file in master branch

Change 3.0-develop to 3.0

- Update default version in spec

Change in branch VersionVSS in Vehicle.vspec. Remove default for label.

- Update version in html documentation

Update `Latest Released Version` in file menu-footer.html

- Branch off to release branch

"Create branch release/3.0"

- Create version tag

- Create log history since last release
- Draft release notes
Can be done by github UI, release note can be created by "Generate Release notes"
Create summary
If feasible, add outlook on upcoming changes (e.g. complex data types, profiles/overlays)

- Create serialised files

by "make xxx"
Possibly make travis_targets, ambition include all "official" tools. Check if feasible to include "binary" (might be target specific)
Create *.tar.gz, specify which files to include. Possibly by Makefile.

- Publish in github, incl. files, documentation, release notes & history 

Attach binaries. Json as stand alone to simplify upload in online viewers
source code automatically attached
- Merge "release/3.0" to "master"
- Prepare for next release (e.g. update version)

Change VERSION in master to 3.1-develop
Change version in vspec
Add update on master branch (only)


