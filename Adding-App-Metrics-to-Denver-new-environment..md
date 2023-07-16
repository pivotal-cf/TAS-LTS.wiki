**1Password credentials generation**

0. Login to 1Password
	- 0.1 Find for example '_ops-manager-4-0_' in folder '_AOA Legacy/Logins_' or just search 'keyword'.
	- 0.2 Clone that folder.
	- 0.3 Change URL to your environment URL, save.
	- 0.4 Change name(whatever you want, just pay attention that you will use that name in the future so you can specify the version of ops manager).
	- 0.5 Find '_cf-login-tas40_' in same folder as '_ops-manager_'.
	- 0.5 Clone that.
	- 0.6 Change the login URL to your new environment login URL.
	- 0.7 Change name (same logic as in step 0.4)
	- 0.8 Change domain to '_sys.hw.your_new_doman.cf-denver.com_'.
	- 0.9 Login to your newly created ops manager.
	- 0.10 Click on '_VMware Tanzu Application Service_'
	- 0.11 Open '_Credentials_' tab.
	- 0.12 Find '_Admin credentials_' in UAA section and click on '_Link to credentials_'.
	- 0.13 Copy password.
	- 0.14 Open in 1Password your copied folder of '_cf-login-pas40_'.
	- 0.15 Paste the password in the 'password' section. 


(Shell scripts changes)
1. In terminal use this command '_fly --target hw-denver login --concourse-url https://concourse.cf-denver.com --team-name healthwatch_'
	- 1.1 if you have problem with fly versions 6.7->5.8, you need to download fly previous version from https://github.com/concourse/concourse/releases/tag/v5.8.0
	- 1.2 unzip file, write in terminal '_which fly_' -> this will output path to fly(usually its '/usr/local/bin/'), after it "_mv 'flyfile'_" to that path.
	- 1.3 Repeat step 1
2. Checkout to '_main_' branch
	- 2.1 Change in file '_catalyst/ci/scripts/set-pipeline.sh_' every line with path of your previous environment to your new environment path (usually they are on lines 27,28,34,35,36,38)
	- 2.2 Change in file '_catalyst/ci/tasks/install-tile-on-acceptance.yml_', in section '_network-properties->network->name: hw-new_created_environment_name-pas-subnet_' (usually on line 43).
	- 2.3 Same for '_catalyst/applications/metric/build.gradle.kts_' '_sysDoman=sys.hw-your_new_environment_name.cf-denver.com_' (usually on line 77).
	- 2.4 Change in file '_catalyst/platform-support/scripts/create-uaa-client.sh_' on line 10 the 1Password path to your newly cloned '_cf-login-tas40_' name.

(run set-pipeline.sh script)

3. Cd to '_catalyst/ci/scripts/_' and run '_./set-pipeline.sh_'.

4. If you don't have '_cf-uaac_' run in the terminal '_gem install cf-uaac_'.
	- 4.1 cd your terminal to '_catalyst/platform-support/scripts_' and run './create-uaa-client.sh'

5. Add to '_Ops manager_' '_App Metrics_' and '_Metrics store_'.

6. Configure them

7. Add to git your changes done on step 2, commit and push them.

8. As result on Concource/healthwatch/catalyst (https://concourse.cf-denver.com/teams/healthwatch/pipelines/catalyst) 'build-product' and all in right side of 'build-product' will be runned.

