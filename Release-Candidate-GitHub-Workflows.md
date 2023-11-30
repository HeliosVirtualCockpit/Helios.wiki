# GitHub Workflows for Build
There are three workflows which are intended to be used in the preparation of a release, and they all rely on Helios's release candidate Branch & Tag naming conventions.
1. Branches for Release Candidates are numbered sequentially, and are of the form `rc16nnn` where `nnn` is the release number.
2. Tags for the release candidates are of the form `1.6.nnnh.b` where `nnn` matches the release candidate branch.  `h` is the hotfix number, and `b` is the sequential build number.

## The Workflows
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/daa139cf-f6e8-4e06-a7d9-d6287159659d)
### Prepare Environment for New Release Candidate
This workflow is triggered manually and only runs against the `master` branch. It checks previous candidate release branches on remote
and then creates a new branch with a name incremented by 1.  This new branch is based on `master`.
Finally it creates an initial tag for the release builds.

![Manually Triggering the Workflow](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/376f1354-4d21-475b-b890-a49112930d58)


#### Example
The last release of Helios to ship was 1.6.789 and was released from the release candidate branch `rc16789`.
The final build for rc16789 was tagged with 1.6.7892.3 ie two hotfixes and 3 builds.

When the Prepare workflow runs, it will create a new branch called `rc16790` from `master` and push an initial tag for the release candidate of `1.6.7900.0` 

### Build Release Candidate & Create MSI Files
This workflow is intended to produce a new Helios build on a push on 
a release candidate branch.  On successful build and packaging, the files
are zipped and cached for use by the publishing workflow.

### Publish Draft Release Workflow from Zip files held in Cache
This workflow needs to be triggered manually on a Release Candidate branch which has
a name in the form "rc16nnn".  The workflow attempts to find a valid cache containng
the installer files built by the pre-release Build workflow, and then it creates a new
draft replease and uploads the installer files.  The workflow will also create a new 
build tag with the next sequential number.
Correct Tag and Branch naming conversions are critical to the success of this workflow.
