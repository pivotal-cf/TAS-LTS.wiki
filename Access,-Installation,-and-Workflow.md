- [[Curriculum]] > [[Access, Installation, and Workflow]]
- 
- Steps to obtain access
    - Create a GitHub account
    - Enable 2 factor authentication on it
    - Reach out to Justin Halliwill (add as a watcher) via [HelpNow+](https://help.vmware.com/create-ticket/134fca76-0819-4c43-afaa-4779e4b19944) with the following information
        - Email
        - GitHub ID
        - Notice about enabled 2FA
        - Request access to the GitHub orgs and corresponding teams
            - `pivotal-cf` org and `denver` team
            - `pivotal` org and `All-Pivotal` team
        - Request access to the following repos, whatever is necessary for your current responsibilities
            - Tooling
                - https://github.com/pivotal-cf/denver-bash-it
                - https://github.com/pivotal-cf/denver-locks
                - https://github.com/pivotal/smith
            - App Metrics
                - https://github.com/pivotal-cf/catalyst
            - Log Store
                - https://github.com/pivotal/log-store-release
            - Metric Store
                - https://github.com/cloudfoundry/metric-store-rampup
                - https://github.com/orgs/cloudfoundry/teams/cf-metric-store
            - Healthwatch
                - https://github.com/pivotal/healthwatch
         - Request access to the CI pipelines for all projects from [here](https://runway.eng.vmware.com/namespaces). Pipeline namespace names started with the phoenix prefix. (reach out to the someone from appropriate team). Pipelines are under this [path](https://runway-ci-sfo.eng.vmware.com/), with names starting with the phoenix prefix.
            - `App Metrics(catalyst)` pipeline [url](https://runway-ci-sfo.eng.vmware.com/?search=team%3Aphoenix-catalyst)
            - `Metric Store` pipeline [url](https://runway-ci-sfo.eng.vmware.com/?search=team%3Aphoenix-metric-store)
            - `Log Store` pipeline [url](https://runway-ci.eng.vmware.com/teams/tanzu-log-store/pipelines/log-store). Log Store's pipeline at the moment is on the runway-ci instead of runway-ci-sfo.
            - Below are the links for secrets in the vault:
              * https://runway-vault-sfo.eng.vmware.com/ui/vault/secrets/runway_concourse/show/phoenix-healthwatch-2-2/healthwatch
              * https://runway-vault-sfo.eng.vmware.com/ui/vault/secrets/runway_concourse/show/phoenix-healthwatch-2-3/healthwatch
              * https://runway-vault-sfo.eng.vmware.com/ui/vault/secrets/runway_concourse/show/phoenix-catalyst/catalyst
              * https://runway-vault-sfo.eng.vmware.com/ui/vault/secrets/runway_concourse/show/phoenix-metric-store/metric-store
              * https://runway-vault-sfo.eng.vmware.com/ui/vault/secrets/runway_concourse/show/phoenix-log-store/log-store
            - `Healthwatch` pipeline [url](https://runway-ci-sfo.eng.vmware.com/?search=team%3Aphoenix-healthwatch-2-2)
         - Should create a google account by VMWare e-mail. Open [HelpNow+](https://help.vmware.com/create-ticket/134fca76-0819-4c43-afaa-4779e4b19944) ticket like the following
            - In the `Description` field write the following: `Need Google Apps (vmware.com Gsuite) access`
            - Add as a watcher Sargis Boyajyan and Justin Halliwill
        - Need to ask to add your name to the LDAP group for log store Runway access. Reach out to someone from the Log Store team (Meri Yeghiazaryan or Gevorg Gevorgyan) to add your VMware username to the `log-store-release/ci/runway/tanzu-log-store-namespace.yaml` file
        - Open the following links, request access to the following GSuite folders
            - [Observability > Projects > App Metrics > Maintenance Mode](https://drive.google.com/drive/u/0/folders/1v8jze0GjW8u1_01Z4OjzgqMxwQHIedC3)
            - [Observability > Observability Data Services > Log Store > Log-store-LTS](https://drive.google.com/drive/folders/1dCo7qWysaGg5jyZQymb0eZQIVYVE0uYR)
        - Request to the team members give access to the `CF-Denver`, `CF-log-cache`, `CF-Log-Store-cfls`, `appwatch` projects in GCP as an owner Role. **Tip**: Someone with owner permissions, such as a more senior member of the team, can get you much quicker access to this than you'd get from a support ticket.
        - 1Password access is requested via [TOBSSRE JIRA](https://confluence.eng.vmware.com/display/OBR/_Requesting+Access+and+Permissions#id-_RequestingAccessandPermissions-Newuseraccesstoresources) request access to the TOBs 1Password and the aoa and aoa-legacy vault
            - Install 1Password and the CLI with Homebrew 
              - brew install --cask 1password # 1password desktop agent
              - brew install --cask 1password-cli # 1Password cli
              - xcode-select --install # The cli also requires xcode so if that is not installed install it
            - Configure the 1Password Desktop Client
              - Login and open preferences
              - Enable Touch Id
              - ![1Password-TouchId](https://user-images.githubusercontent.com/26228421/223491165-628a9a8e-5a04-4df2-887a-1917d6d02e43.png)
              - Connect with CLI to allow the CLI to access the 1Password vault
              - ![1Password-CLI](https://user-images.githubusercontent.com/26228421/223491297-ffd09a63-934d-4b6b-b93d-a933794ca147.png)
        - Add all necessary workspaces to the slack account
            - Open Slack's application
            - Click on the `+` on the upper left side of the window
            - Click on the `Find more workspaces` and navigate Vmware, Wavefront, and Pivotal to add those to the slack account
        - Go to https://vmware.interrupt.ist/login, sign in with slack, select VMWare workspace and push Allow button. Use pcf-metrics team.
            - Add your name by slack's user id like previous names in the [mentionMappings](https://heyinterrupt.com/manage/team/XSS6ADF6N8VZ/admin/yaml) section
        - Go to https://pair.ist/, login with credentials from LastPass (search pair.ist), (skip it, need additional investigation).
            - pair.ist UI
            - For more details about Pairist see [here](https://heyinterrupt.com/help/plugin/pairist.v2)
        - Reach out to one of the owners (f.e Sargis Boyajyan or @sboyajyan on Slack) to request access to the following Pivotal Tracker projects:
            - https://www.pivotaltracker.com/n/projects/2484496 (to pass all labs for onboarding process)
            - https://www.pivotaltracker.com/n/projects/2498477 (to manage tasks in the sprint planning)
        - In case of any problems or need of new permissions out of this list, contact Sargis Boyajyan (sboyajyan@vmware.com or @sboyajyan on Slack) to have this list updated.
- Installation
    - Workspace setup
        - Our tooling and guides assume the following convention: all repositories should be cloned under `~/workspace`, unless otherwise specified
        - Some guides and tools go so far as to assume that your username is the generic `pivotal`, from the days of old in which we all used shared iMacs in a pairing setup in offices, thus some guides will refer to `/Users/pivotal/workspace`. If this is the case, don't let it trip you up; simply replace `pivotal` with your username or use the standard *nix convention of `$HOME/workspace` or `~/workspace`
        - You may want to follow GitHub's guide on [Connecting to GitHub with SSH](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh) to make the process of cloning repositories easier
    - For a streamlined install experience...

```shell
cd ~/workspace
git clone git@github.com:pivotal-cf/denver-bash-it.git
cd denver-bash-it
./install.sh healthwatch
# healthwatch is the closest profile we have to
# App Metrics' tooling needs. You can also insert any
# (valid) arbitrary string or name (e.g. Dog) and it will
# do the general installation without a specific profile.
```

    - And don't forget to clone the repositories you just requested access to!

```shell
cd ~/workspace
# All support
git clone git@github.com:pivotal-cf/denver-locks.git
git clone git@github.com:pivotal/smith.git
# App Metrics support
git clone git@github.com:pivotal-cf/catalyst.git
# Log Store support
git clone git@github.com:pivotal/log-store-release.git
```

- Workflow
    - Concourse CI/CD access
       -  Access to `concourse.cf-denver` for example for the metric-store-log-cache team
       - ` fly --target cf-denver login --concourse-url https://concourse.cf-denver.com/ --team-name metric-store-log-cache
fly -t cf-denver set-team -n metric-store-log-cache --github-user user_name` 
    - PivotalTracker
        - PivotalTracker is the tool created by Pivotal for tracking work done towards "stories" (units of work, feature requests, bugs, etc.). This should feel fairly familiar if you've worked with other Kanban boards or ticketing systems. Just in case, though, here's some supplemental information about PivotalTracker
        - [PivotalTracker YouTube channel](https://www.youtube.com/user/PivotalTracker/videos)
        - [Tracker Story Workflow](https://www.youtube.com/watch?v=k1RgwNK8EOQ) to learn more about story state
        - As your introduction to Tracker and the products you'll be working with, you may want to go through the `onboarding-lite` track of the [pivotal/cf-onboarding](https://github.com/pivotal/cf-onboarding) repo. If your facilitator hasn't already helped you with this, simply clone the repo, and run the `./build` script with the argument `local`, and import the resulting `onboarding-tracker.csv` into your PivotalTracker board.
    - Test-Driven Development (TDD)
        - Standard practice for the development of all TAS components has (generally) been to create code using Test-Driven Development, where you write a failing test to prove a lack of a specific piece of desired functionality, and __then__ write the actual code to satisfy that test. We think it's pretty neat--please keep this convention.
        - http://letmegooglethat.com/?q=test-driven+development
    - Coding conventions
        - The author of this document is not aware of any specific convention or style that has been followed in the creation of these repositories. However, everyone's life should be easier if you take a little time to study the repositories you'll be making changes to and model your changes after whatever conventions and styles you see.
    - Commit message conventions
        - Typically, every commit should include the Tracker story ID of the story that prompted the code change, so that future people who look at this code can see the reason behind and context for that change.
    - What else should I know to be able to work on these projects?
        - Log Store and Metric Store use Golang
        - App Metrics uses Kotlin and JavaScript
        - So you'd feel most capable of working across all three with...
            - [A Tour of Go](https://tour.golang.org/welcome/1)
            - [A lab on converting Java into Kotlin](https://developer.android.com/courses/pathways/kotlin-for-java)
                - **Note:** This is technically for Android developers, but the process of translating your Java knowledge into Kotlin knowledge should be helpful.
            - Existing React and JavaScript knowledge--if you were hired to do front-end work, the React and JavaScript code should be within your comfort zone already. If not, here's the basic [Intro to React](https://reactjs.org/tutorial/tutorial.html)
    - What should I do when I don't know what to do?
        - Find and send a message to the Slack channel most likely to be able to answer your question. Even if they don't know how to answer it, they'll probably point you to the channel that can (still try your best to target your question accurately, though).
- Running App Metrics
    - Option 1: `cd  ~/workspace/catalyst/platform-support/postgres-with-certs && ./postgres -c -gc` to connect to the the Database via Docker which will be installed on your Mac, then navigate Gradle button in the IntelliJ and double click `Gradle/:applications/Tasks/application/run` to run APM in IntelliJ. After successfully running open localhost (localhost:8071) in the browser with appropriate credentials to open AM. For credentials reach out to team members or navigate `cf-login-tas212` in the 1Password for username and password.
    - Option 2:

```shell
cd ~/workspace/catalyst
# Run tests
./gradlew test
# Build it
./gradlew build
# Run it for manual testing
./gradlew run
```

    - Option 3: push code to `main` branch of `catalyst` repo and watch the pipeline
