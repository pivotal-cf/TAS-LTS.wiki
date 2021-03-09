- [[Curriculum]] > [[Access, Installation, and Workflow]]
- 
- Steps to obtain access
    - Create a GitHub account
    - Enable 2 factor authentication on it
    - Reach out to Katie Tole via Slack or email with the following information
        - Email
        - GitHub ID
        - Request access to the following repos, whatever is necessary for your current responsibilities
            - Tooling
                - https://github.com/pivotal-cf/denver-bash-it
                - https://github.com/pivotal-cf/denver-locks
                - https://github.com/pivotal/smith
            - App Metrics
                - https://github.com/pivotal-cf/catalyst
            - Log Store
                - https://github.com/pivotal/log-store-release
        - GitHub orgs and corresponding teams
            - `pivotal-cf` org and `denver` team
            - `pivotal` org and `All-Pivotal` team
        - Request access to VMware GSuite
        - ...and GSuite folders
            - Observability > Projects > App Metrics > Maintenance Mode
            - Observability > Observability Data Services > Log Store > Log-store-LTS
        - Official VMware-owned/created LastPass account
        - LastPass access to `Shared-PCF Metrics`
        - VMware Slack workspace
        - Interrupt.ist Slack bot, pair.ist
        - Okta access for Pivotal VPN until Toolsmiths moves onto VMware VPN
    - If she replies back that any of these requests are outside of her responsibility, contact John Cornish (jcornish@vmware.com or @jcornish on Slack) to have this list updated to not be a nuisance to her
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
    - PivotalTracker
        - PivotalTracker is the tool created by Pivotal (duh) for tracking work done towards "stories" (units of work, feature requests, bugs, etc.). This should feel fairly familiar if you've worked with other Kanban boards or ticketing systems. Just in case, though, here's some supplemental information about PivotalTracker
        - [PivotalTracker YouTube channel](https://www.youtube.com/user/PivotalTracker/videos)
        - [Tracker Story Workflow](https://www.youtube.com/watch?v=k1RgwNK8EOQ) to learn more about story state
    - Test-Driven Development (TDD)
        - Standard practice for the development of all TAS components has (generally) been to create code using Test-Driven Development, where you write a failing test to prove a lack of a specific piece of desired functionality, and __then__ write the actual code to satisfy that test. We think it's pretty neat--please keep this convention.
        - http://letmegooglethat.com/?q=test-driven+development
    - Coding conventions
        - The author of this document is not aware of any specific convention or style that has been followed in the creation of these repositories. However, everyone's life should be easier if you take a little time to study the repositories you'll be making changes to and model your changes after whatever conventions and styles you see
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
    - Option 1: Double click `Gradle/:applications:metrics/Tasks/application/run` to run APM in IntelliJ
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
