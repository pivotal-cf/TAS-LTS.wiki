1. Clone denver-bash-it project in ~/workspace directory
   <pre><code>git clone git@github.com:pivotal-cf/denver-bash-it</pre></code>
2. Need to make some changes before running ./install.sh healthwatch
3. It is running commands of `denver-bash-it/install/healthwatch.sh` file.
4. On this file you should change ruby version `ruby_version=$(cat $HOME/workspace/pcf-tile-pipeline/.ruby-version)` instead `ruby_version=2.6.8`
5. You can get an error if the projects exist in your workspace dir, check projects, and comment on the lines
6. Also I got a error for last line, but it wasn't necessary for me.   
   `cf install-plugin -f "$(cd $(dirname $0); pwd -P)/pcf-event-alerts-cli-plugin-macosx64-1.1.1"`
7. Check Java version, should be `openjdk version "17.0.2"`, download openjdk Java and set on this command 
   - `export JAVA_HOME=/Library/Java/JavaVirtualMachines/adoptopenjdk-17.jdk/Contents/Home`
8. Run:
    <pre><code>cd ~/workspace/denver-bash-it 
   ./install.sh healthwatch</pre></code>
9. Check if do you have google cloud (`gsutil version`).
10. Check if do you have CF-Denver project in gcloud (https://console.cloud.google.com/)
11. RUN:
    <pre><code>~/workspace/healthwatch/scripts/bake.sh ~/workspace/healthwatch/</pre></code> 
12. For creating exporter to RUN commands:
    <pre><code>cd ~/workspace/healthwatch
    RELEASE_VERSION=2.2.1-build.11 METADATA_FILE_NAME=healthwatch-pas-exporter.yml PREBUILT_RELEASE_DIR=~/workspace/healthwatch/releases/release-tarballs TILE_NAME=p-healthwatch2-pas-exporter ./scripts/bake.sh</pre></code>

