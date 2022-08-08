# Metric Store release 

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

#### Downgrade create-dev-release and metric-store-release-version pivnet(GSS) resource version, and set fresh version for working triggering pipeline jobs for allow running pipeline completely and allow to work all triggered jobs.
- job create-dev-release uses bumping this version, and if after bumping there is no new version in history this job will be triggered to start the next job BAKE-PASS_TILE
metric-store-dev-release-version.  
https://storage.cloud.google.com/metric-store-ci-notifications/metric-store-dev-release-version?authuser=0
- BAKE-PASS_TILE bumping metric-store-release-version and Bake .pivotal tile with bumped version.
(https://storage.cloud.google.com/metric-store-ci-versions/metric-store-release-acceptance-tile?authuser=0)
metric-store-release-version/metric-store-release-acceptance-tile
- Install-on-PCF-2-* jobs if don't run before with this metric-store-release-version will be triggering and running, but the Important thing is if one of those jobs has triggered before for this version pipeline not be continue to the next job.

#### Then needs to roll back CI commits. Just look Metric Store CI user changes and rollback all changes(go version, .final_builds, releases/metric-store, src/internal/version/version.go). It is to avoid 1st issue.

