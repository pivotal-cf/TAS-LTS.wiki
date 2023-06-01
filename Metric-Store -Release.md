# Metric Store release 

- [CI] bump version by updating [metadata.yml](https://console.cloud.google.com/storage/browser/_details/p-metric-store-release/pivnet/metadata.yml?project=cf-loggregator-log-cache)
- [CI]run [build-final-release](https://concourse.cf-denver.com/teams/metric-store-log-cache/pipelines/acceptance/jobs/build-final-release)
- [VERIFY] new release commit including a new final_release
- [VERIFY] metric-store-release tagged at appropriate commit
- [VERIFY] draft github release (no release notes yet)
- [VERIFY] [bosh.io](https://bosh.io/releases/github.com/cloudfoundry/metric-store-release?all=1) contains new final release
- Publish github release with changelog from this story
- [CI] run [Bake Final Tile](https://concourse.cf-denver.com/teams/metric-store-log-cache/pipelines/acceptance/jobs/Bake%20Final%20Tile) will create release candidate final tile 
- Add version cloning into OSM, Go to https://osm.eng.vmware.com/ 
   - Navigate to Add a Version / Clone Packages
   - Fill all the fields exp: https://osm.eng.vmware.com/oss/#/version-cloning-requests/34835
- Run [OSSPI pipeline](https://runway-ci.eng.vmware.com/teams/tobs-k8s-group/pipelines/osspi-metric-store) with new version(added in OSM)
- After getting lisence file run following commands for getting ODP file 
  <pre><code>git clone https://gitlab.eng.vmware.com/core-build/odpclients.git</pre></code>
  In odpclients/etc/config.txt file neet to be added the following field
   - username(osm)
   - password(osm) 
   - APIKey(OSM credentials) e.i. hmanukyan@vmware.com:$API_TOKEN 
  <pre><code>/usr/bin/python3 -m venv venv
  source venv/bin/activate
  which python
  #Update pip version before running the next scripts(shown error in warning part)
  python -m pip install -r etc/build-requirements.txt
  python -m pip install -r etc/requirements.txt
  python odpctl.py --help
  #id is an OSM release id 
  python odpctl.py skeleton -d  VMware-p-metric-store-1.6.0-ODP -id "34835" -pull_src 
  </pre></code>
- Tar the resulting file: `tar -czvf <FILE_NAME>.tgz <OUTPUT_FOLDER_NAME>`.
  <pre><code>tar -czvf VMware-app-metrics-2.2.0-ODP.tgz VMware-app-metrics-2.2.0-ODP</pre></code>
- [Upload alongside the release on Tanzu Network](https://docs.google.com/document/d/1JYQ0C2PfU-D4kUO8sU91_nXfhUsxqHO0Tvr047eeIYs/edit#bookmark=id.fvpr0dbmk3ic)
- upload OSL file to [gcs](https://console.cloud.google.com/storage/browser/p-metric-store-release/osl)
- [CI] run [Push to Pivnet](https://concourse.cf-denver.com/teams/metric-store-log-cache/pipelines/acceptance/jobs/Push%20to%20Pivnet)
- Update release documentation
- Edit [release on PivNet](https://network.pivotal.io/products/p-metric-store) and make public






### When release processes run already but need to make some changes in code.
When already run `Bake-final-tile` and preparing for the next release, but needs to make changes in code MS doesn't have rollback functionality and you should make rollback manually.
To avoid that kind of errors
   1. when run: `bosh -n create-release..`
       > Release 'metric-store' version '1.5.5' already exists
      ###### Because the bosh command will create some release .yml files and commit, but you already have those files
   2. when run: `git tag "${tag_name}" ${final_release_sha}`
      > `fatal: tag 'v1.5.5' already exists`

***
   
      
#### In the first step need to remove the version tag from GitHub to avoid 2nd issue.

#### Downgrade [metric-store-dev-release-version](https://storage.cloud.google.com/metric-store-ci-notifications/metric-store-dev-release-version?authuser=0)  and [metric-store-release-version](https://storage.cloud.google.com/metric-store-ci-versions/metric-store-release-acceptance-tile?authuser=0) pivnet(GCS) resource version, and set fresh version for working triggering pipeline jobs for allow running pipeline completely and allow to work all triggered jobs.
- `create-dev-release` job uses bumping [metric-store-dev-release-version](https://storage.cloud.google.com/metric-store-ci-notifications/metric-store-dev-release-version?authuser=0) version, and if after bumping the bumped version is a fresh version this job will be triggered to start the `BAKE-PASS_TILE` job. If i.e. you want to release 1.5.5 version you need to set 1.5.4-dev.(some fresh id)

- `BAKE-PASS_TILE` bumping [metric-store-release-version](https://storage.cloud.google.com/metric-store-ci-versions/metric-store-release-acceptance-tile?authuser=0) and Bake .pivotal tile with bumped version. The same way downgrade build version file.

- Install-on-PCF-2-* jobs if don't run before with this `metric-store-release-version` will be triggering and running, but the Important thing is if one of those jobs has triggered before for this version pipeline not be continue to the next job.

#### Then needs to roll back CI commits. Just look Metric Store CI user changes and rollback all changes(go version, .final_builds, releases/metric-store, src/internal/version/version.go). It is for to avoid 1st issue.

