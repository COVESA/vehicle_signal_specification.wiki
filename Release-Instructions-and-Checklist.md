# Introduction

This page include detailed instructions on how to create a release but also serves as a page to follow up on plans and progress for upcoming releases

*Note: This page currently focus on releases from master branch, which from 2023-10-01 only will be used for major releases. Minor releases will be managed from a branch `<major>.X`, like `4.x`. This page does not yet fully reflect that.*

Related issues/PRs for reference
* [473](https://github.com/COVESA/vehicle_signal_specification/issues/473)
* [646](https://github.com/COVESA/vehicle_signal_specification/issues/646)
* [704](https://github.com/COVESA/vehicle_signal_specification/issues/704)
* [707](https://github.com/COVESA/vehicle_signal_specification/pull/707)

# Status of upcoming releases

## VSS-tools 6.2

Planned December 2026

## V6.1

Released September 2026

## V6.0

Released Jan 2026

## V5.1

Released July 2025 (only VSS)

## V5.0

October 2024

## V4.2 

May 2024


## V4.1

Official Release 2023-12-22

## V4.0

Official Release 2023-05-22

# V3.1.1

Released: 2023-03-01

# V3.1

Released: 2023-02-24

# V3.0

Released 2022-08-09



# Instructions on how to create a release

## Create a checklist for the planned release

Copy the checklist below


- [X] Create a checklist for the planned release
- [X] Remove deprecated content 
- [X] Decide on PRs, which should be included
- [X] Decide on version number to use
- [X] Update CHANGELOG
- [X] Update VSS-tools version
- [X] Update tools on main repository
- [X] Update default version in spec
- [X] Update version in html documentation
- [ ] Update master branch with changes
- [X] Check links in *.md files and generated documentation
- [X] Perform Testing
- [ ] Create version tag
- [ ] Create output artifacts
- [ ] Create Github Release
- [X] Create release/maintenance branch
- [X] Tag `vss-tools`
- [ ] Prepare for next release (e.g. update version)
- [ ] Wait 2 weeks
- [ ] Create official release
- [ ] Merge/Cherry-pick relevant changes (if any) from release branch back to master

## Decide on PRs, which should be included

This concerns pull requests for both `vehicle_signal_specification` and `vss-tools` repositories. This is typically discussed and agreed in the weekly VSS meetings. Update the `TODO` list.

## Decide on version number to use

VSS intend to use [PEP](https://peps.python.org/pep-0440/) compliant version numbers. For versions to be released further limited by versions supported by [PyPI](https://pypi.org/).


* X.Y or X.Y.Z - A released version.
* X.Y.devN, N starting from 0 - Developer builds - normally not published to PyPI.
* X.YaN, N starting from 0 - Pre-releases, may be published to PyPI if needed for testing purposes.
* X.YrcN, N starting from 0 - Release candidates, to be published around two weeks before a major/minor release.

Versions are typically named as `X.Y.Z` where X is major version, Y minor version and Z patch version. In many cases only `X.Y` is used if Z is 0.
General approach is to use `(X+1).0` if there are major additions or major changes causing incompatibility, otherwise use `X.(Y+1)`. A draft version number (e.g. `X.Y.dev0`) shall already be in use on `master` branch, and it must be decided if that number shall be used for the release (i.e. only remove `-develop`) or if a different number shall be used.

## Create release branch

To avoid "locking" the master branch, it is recommended to prepare the release in a `release/X.Y` branch (for both vss and vss-tools). When finished relevant parts shall be merged back to master or relevant maintenance branch.

Remaining work can be performed in release branch

## Remove deprecated content 

If preparing a major release (i.e. `X.0`) then all code/content/signals that has been marked as deprecated within previous releases shall be removed.
Search for `deprecation:`in *.vspec files. Also search for deprecation/deprecated in documentation and tools.

## Update CHANGELOG

For both VSS and VSS-tools repo, update CHANGELOG file with noteworthy changes

## Update VSS-tools version



Change version in [pyproject.toml](https://github.com/COVESA/vss-tools/blob/master/pyproject.toml), typically to a RC version like 4.1rc0
See https://github.com/COVESA/vss-tools/wiki/PyPI-packing
Also see [vss-tools README](https://github.com/COVESA/vss-tools/blob/master/README.md) on how to do it with bump-my-version

```bash

(.venv) erik@vbox:~/vss-tools$ pip install bump-my-version
(.venv) erik@vbox:~/vss-tools$ bump-my-version show-bump
  Specified version (6.0.0-dev0) does not match last tagged version (4)                                                                                                                                                                                
6.0.0-dev0 ── bump ─┬─ major ─ 7.0.0-dev0
                    ├─ minor ─ 6.1.0-dev0
                    ├─ patch ─ 6.0.1-dev0
                    ├─ pre_l ─ 6.0.0-rc0
                    ╰─ pre_n ─ 6.0.0-dev1

.venv) erik@vbox:~/vss-tools$ bump-my-version bump pre_l
  Specified version (6.0.0-dev0) does not match last tagged version (4)               
```

*Warning is expected as we do not have all tags in the same branch*

Upload directly to the `release/X.Y` branch or create a pull request.

Update `uv.lock` by doing `uv lock -U`

You can also (preferably) create and upload a release candidate to PyPI already now, see [instructions](https://github.com/COVESA/vss-tools/wiki/PyPI-packing). Verify that it exists on [pypi](https://pypi.org/project/vss-tools/).
If you create a pypi release also upload corresponding tag to github repo for traceability (no `v` as prefix.). 

## Update tools on main repository

This is currently performed by changing [scripts/install_vss_tools.sh](https://github.com/COVESA/vehicle_signal_specification/blob/master/scripts/install_vss_tools.sh).
This can be performed first when all pull requests intended for `vss-tools` for this release have been merged and a pypi release created

*Note that this may change!*

*Remember to change back to "master" when merging back*

## Update `VERSION` file in master branch

*No longer used!*

## Update default version in spec

Update default values for signals in branch `VersionVSS` in file `spec/Vehicle/Vehicle.vspec`.
For `VersionVSS.Label` there shall be no default value for released versions (i.e. use `''`). For pre-releases `default: 'dev'` shall be used.

*No reason to include `rcN` suffix here*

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
  default: ''
  description: Label to further describe the version.

```

## Update version in html documentation

(Only if releasing "latest" version, like releasing 6.0 or 5.1 if last was 5.0, but not if releasing 5.2 if 6.0 already has been released)

The [generated documentation](https://covesa.github.io/vehicle_signal_specification/) mentions latest released version:

![image](https://user-images.githubusercontent.com/30996601/183043043-c1736015-47b1-43fd-8f78-1154219af90a.png)

This is updated by changing version number after `Latest Released Version:` in `docs-gen/layouts/partials/menu-footer.html`

*No reason to include `rcN` suffix here*

*For minor releases it can be updated, but does not necessarily needs to be merged back to master!*

## Update remote/official branch with changes

Create commit, upload to fork of `vehicle_signal_specification` repository. Create pull request. Review and Merge

(Now make sure that no other commits are merged before tagged)

## Check links in *.md files and generated documentation

This is to verify that there are no dead links, see [file](https://github.com/COVESA/vehicle_signal_specification/blob/master/docs-gen/README.md).

(Not necessary for minor release)

## Perform Testing

Run at least all tools from Makefile and verify that changes (if any) are as expected.

Compare output with base release (do a diff)

## Create version tag (for both VSS and VSS-Tools)

Can be performed locally and pushed to official VSS repository. Example below based on assumption that https://github.com/COVESA/vehicle_signal_specification is referenced by the remote `upstream`. 

(For release candidate vX.YrcN, where N starts with 0)

**For vss start with `v`, for vss-tools start with number**


```
git tag v3.0
git push upstream v3.0
```

For VSS we also maintain a vX tag that points to the last vX.Y branch. When creating to a new release you need to move the tag to the new release

### VSS

For VSS it is recommended to trigger a build of a draft release, that will automatically create a tag. Then give number without `v`, a `v` will anyway be appended when tagging.

![image](https://github.com/user-attachments/assets/1e9d7ba1-1673-4d70-84e3-599297813e5b)

Another example

![image](https://github.com/user-attachments/assets/29c37ad2-8024-4ee1-9bc1-23a1a75b91d1)

Tagging will be performed when release is published.

## Create Github Release

This assumes that you have run the "Create Draft Release" action

### Draft release notes

* Use the draft release you have created
* Select release branch and previous tag and click `Generate release notes`. For minor releases no pull-requests will be presented
* Remove the `## New Contributors` section if present.
  * From 6.0 no longer removed
* Set as pre-release if rc, otherwise latest
* Add a section `## Changes with this release` on top - Possibly take content from `CHANGELOG.md`

Template:
```
## Changes with this release:
### Change 1
### Change 2

*See [VSS CHANGELOG](https://github.com/COVESA/vehicle_signal_specification/blob/master/CHANGELOG.md) and [VSS-Tools CHANGELOG](https://github.com/COVESA/vss-tools/blob/master/CHANGELOG.md) for more information. For complete list of commits see below.*
```

### Sanity check of artifacts - verify that content is as expected

Compare with previous releases


### Publish release

If everything looks as expected, possibly after review by VSS colleagues, edit the release and publish it.


- Branch off to release branch

* Unless you already have done this!*

## Changing from rc to real release (or create new rc)



Idea is that after release candidate has been released, any changes for the release shall be directed to the 
release branch (like `release/4.0`).

What to do:

* Check if there are new PRs
* Update version where needed 
  * vss-tools : `pyproject.toml`(with bump-my-version)
* Create new pypi release
* Create and upload new tags for vss-tools
* Create new release
  * Update vss-tools dependency in `scripts/install_vss_tools.sh`
* Upload/Replace "high level" tag, like `v5`pointing to latest `v5.X` tag/release

Make sure to include new artifacts, and copy release note text if need

## Create release/maintenance branch (for both VSS and VSS-Tools)

*New process *

* Create a  branch `release/X.Y` or `release/X.Y.Z` (when `Z>0`)  for release candidates of major versions. That prevents the need to "lock" master branch during rc evaluation.
* When a major release is created add a branch for future minor releases, like if `5.0` is released add `5.X`
 
*For vss repo, never delete the release branch, needed by some downstream projects*


##  Tag `vss-tools`

*NOTE: Tags for vss-tools must now follow pypi format, like `X.Y` or `X.Yrc0`*
Github releases does not include submodules. Even if a vss-tools versions indirectly are given by the tag in vss repo, it might be helpful to create a tag also in vss-tools, to make it easier to see which vss-tools versions that is used by each vss version.

General idea (for now), tag and create a branch for fixes, if needed:

* `git push upstream master:release/3.0`
* `git tag v3.0`
* `git push upstream v3.0`



## Prepare for next release (e.g. update version)

### VSS

Update `scripts/install_vss_tools.sh`

The last step is to prepare the master branch for new pull requests. If release version was `3.0`, then a possible identifier for next release in code could be `3.1-dev` (no trailing 0 for master)

* Update default values for signals in branch `VersionVSS` in file `spec/Vehicle/Vehicle.vspec`. Do not forget to add `default: 'dev'`

Run the tools - for example `make csv` and verify that the file name reflects version and the version signals are updated.

Create a pull request, if needed have it reviewed and then merge it to master. After this everything is done and master branch is "unlocked" for merging new pull requests.

### VSS-tools

Change to new version in vss-tools [pyproject.toml file](https://github.com/COVESA/vss-tools/blob/master/pyproject.toml)

Should be of this form (to comply with PyPI rules):
`version ='4.1.dev0'`

```
.venv-vss) erik@vbox:~/vss-tools$ bump-my-version show-bump
  Specified version (6.0.0) does not match last tagged version (4)                                                                                                                                                                                
6.0.0 ── bump ─┬─ major ─ 7.0.0-dev0
               ├─ minor ─ 6.1.0-dev0
               ├─ patch ─ 6.0.1-dev0
               ├─ pre_l ─ invalid: The part has already the maximum value among ['dev', 'rc', 'final'] and cannot be bumped.
               ╰─ pre_n ─ 6.0.0-final1
(.venv-vss) erik@vbox:~/vss-tools$ bump-my-version bump major
```


## Wait 2 weeks

## Create official release

This includes:

Tag a new version in vss-tools, typically to an official version like 4.1,
see https://github.com/COVESA/vss-tools/wiki/PyPI-packing, and upload  a new release.

Tag with official version, update vss-tools  reference, create new release.

Make sure to create and upload a new vss-tools pypi release, see 
## Upload official pypi vss-tools package

Tag and upload new package as described in
https://github.com/COVESA/vss-tools/wiki/PyPI-packing

## Merge/Cherry-pick relevant changes (if any) from release branch back to master

If merging make sure that you get "right versions". Make sure to use new vss-tools.

Make sure that correct version numbers remain after merge


## Update vss-tools compatibility information tests

* Add released version to https://github.com/COVESA/vss-tools/blob/master/tests/backward_compatibility/test_compatibility.py
* Update https://github.com/COVESA/vss-tools/blob/master/README.md#compatibility-with-vss to include latest VSS and VSS-tools version

## Checklist VSS release Template
- [ ] Create a checklist for the planned release
- [ ] Remove deprecated content 
- [ ] Decide on PRs, which should be included
- [ ] Decide on version number to use
- [ ] Update CHANGELOG
- [ ] Update VSS-tools version
- [ ] Update tools on main repository
- [ ] Update `VERSION` file in master branch
- [ ] Update default version in spec
- [ ] Update version in html documentation
- [ ] Update master branch with changes
- [ ] Check links in *.md files and generated documentation
- [ ] Perform Testing
- [ ] Create version tag
- [ ] Create output artifacts
- [ ] Create Github Release
- [ ] Create release/maintenance branch
- [ ] Tag `vss-tools`
- [ ] Prepare for next release (e.g. update version)
- [ ] Wait 2 weeks
- [ ] Create official release
- [ ] Merge/Cherry-pick relevant changes (if any) from release branch back to master

# Workflow for fixing errors in a release

If important errors are found shortly after tagging or possibly even after releasing it is possible to

* Update release notes
* Delete a release and create a new one as described below
* Create a local branch based on the `release/X.Y` branch
* Perform the changes needed
* `git push upstream mybranch:release/3.0`
* `git tag --force v3.0`
* `git push --force upstream v3.0`
* (Re-)create the release, if it previously was removed

Otherwise create a patch release, let release notes contain only changes from previous release, e.g. compare 3.1.1 with 3.1.0

# Patch release

Patch releases can typically be performed using the base `release/X.Y` branch.

# Post-release cleanup

* 6 months after the release the release candidate tags and release candidate releases may be deleted