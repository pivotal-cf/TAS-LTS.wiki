1. clone denver-bash-it project in ~/workspace directory (git clone git@github.com:pivotal-cf/denver-bash-it)
2. Need to make some changes before running ./install.sh healthwatch
3. It looks like `denver-bash-it/install/healthwatch.sh` file and running those commands.
4. This file change ruby version `ruby_version=$(cat $HOME/workspace/pcf-tile-pipeline/.ruby-version)` instead `ruby_version=2.6.8`
5. You can get an error if the projects exist in your workspace dir, check projects and comment on the lines
6. Also I got a error for last line, but it wasn't necessary for me to run   
    cf install-plugin -f "$(cd $(dirname $0); pwd -P)/pcf-event-alerts-cli-plugin-macosx64-1.1.1"
7. run  `./install.sh healthwatch` 
8. install google cloud, if not exist check 
9. Check if do you have CF-Denver project in gcloud (https://console.cloud.google.com/)
10. RUN: `~/workspace/healthwatch/scripts/bake.sh ~/workspace/healthwatch/` 
11. For creating exporter to RUN commands: 
    `RELEASE_VERSION=2.2.1-build.11
    METADATA_FILE_NAME=healthwatch-pas-exporter.yml
    PREBUILT_RELEASE_DIR=~/workspace/healthwatch/releases/release-tarballs TILE_NAME=p-healthwatch2-pas-exporter ./scripts/bake.sh`

