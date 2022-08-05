# V3.0

Target date: 30/06/2022

## Todo
- [x] documentation of layers in tools (@sebastian)
- [x] documentation of layers in vss (@daniel)
- [x] first example file for motorbike layer (if accepted - with remarks!)
- [x] wiper PR
- [x] logo! (Daniel to create PR with logo, try to update documentation with new logo for 3.0)
- [x] tests @danielwilms
- [x] instantiate PR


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

## Create a checklist for the planned release

Add a `TODO` list and copy the checklist from an old release, put them at top of this document. Checklists for older release can be removed.

## Decide on PRs, which should be included

This concerns pull requests for both `vehicle_signal_specification` and `vss-tools` repositories. This is typically discussed and agreed in the weekly VSS meetings. Update the `TODO` list.

## Decide on version number to use

Versions are typically named as `X.Y.Z` where X is major version, Y minor version and Z patch version. In many cases only `X.Y` is used if Z is 0.
General approach is to use `(X+1).0` if there are major additions or major changes causing incompatibility, otherwise use `X.(Y+1)`. A draft version number (e.g. `X.Y-develop`) shall already be in use on `master`branch, and it must be decided if that number shall be used for the release (i.e. only remove `-develop`) or if a different number shall be used.

## Update tools on main repository

This can be performed first when all pull requests intended for `vss-tools` for this release have been merged.

```
git submodule update --init
cd vss-tools
git remote add upstream https://github.com/GENIVI/vss-tools.git
git checkout upstream/master
git add vss-tools
git commit
```
## Update `VERSION` file in master branch

The naming scheme typically used is:
 
* `X.Y` for offical releases
* `X.Y-develop` for ongoing work intended to be released as `X.Y` in master branch 

In most cases this step involves changing `X.Y-develop` to `X.Y`

## Update default version in spec

Update default values for signals in branch `VersionVSS` in file `spec/Vehicle/Vehicle.vspec`.
For `VersionVSS.Label`there shall be no default value for released versions. For pre-releases `default: 'develop'` shall be used.
An example is shown below.

```
VersionVSS.Major:
  datatype: uint32
  type: attribute
  default: 3
  description: Supported Version of VSS - Major version.

VersionVSS.Minor:
  datatype: uint32
  type: attribute
  default: 0  
  description: Supported Version of VSS - Minor version.

VersionVSS.Patch:
  datatype: uint32
  type: attribute
  default: 0
  description: Supported Version of VSS - Patch version.

VersionVSS.Label:
  datatype: string
  type: attribute
  description: Label to further describe the version.

```

## Update version in html documentation

The [generated documentation](https://covesa.github.io/vehicle_signal_specification/) mentions latest released version:

![image](https://user-images.githubusercontent.com/30996601/183043043-c1736015-47b1-43fd-8f78-1154219af90a.png)

This is updated by changing version number after `Latest Released Version:` in `docs-gen/layouts/partials/menu-footer.html`

## Update master branch with changes

Create commit, upload to fork of `vehicle_signal_specification` repository. Create pull request. Review and Merge

(Now make sure that no other commits are merged before tagged)

## Create version tag

Can be performed locally and pushed to official VSS repository. Example below based on assumption that https://github.com/COVESA/vehicle_signal_specification is referenced by the remote `upstream`. 

```
git tag v3.0
git push upstream v3.0
```

## Create output artifacts

Create files to be uploaded

```
make travis_targets
make tar
```

Verify that json file and *.tar.gz files exist.

```
vss_rel_3.0.json
vss_rel_3.0.tar.gz
```

## Create Github Release
### Draft release notes

* Use the github UI at https://github.com/COVESA/vehicle_signal_specification/releases/new to draft a new release. 
* Choose the tag you already have created (e.g. `v3.0`). 
* Use the tag name as release name. 
* Select previous tag and click `Generate release notes`.
* Remove the `## New Contributors` section if present.
* Add summary and outcome sections at top

### Attach binaries

Attach `*.json` and `*.tar.gz` files. The reason for the `*.json` file to be included both explicitly and in the `*.tar.gz` file is to simplify the usage of the JSON file in online JSON editors.

### Save draft



- Branch off to release branch

"Create branch release/3.0"



- Create log history since last release
- Draft release notes
Can be done by github UI, release note can be created by "Generate Release notes"
Create summary
If feasible, add outlook on upcoming changes (e.g. complex data types, profiles/overlays)


- Publish in github, incl. files, documentation, release notes & history 

Attach binaries. Json as stand alone to simplify upload in online viewers
source code automatically attached
- Merge "release/3.0" to "master"
- Prepare for next release (e.g. update version)

Change VERSION in master to 3.1-develop
Change version in vspec
Add update on master branch (only)


