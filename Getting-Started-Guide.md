- [[Curriculum]] > [[Getting Started Guide]]
- 
- 1Password access is requested via [TOBSSRE-JIRA](https://jira.eng.vmware.com/browse/TOBSSRE-6210) request access to the TOBs 1Password and the aoa and aoa-legacy vault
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
        - Reach out to Jeanette Booher and request an access to the secrets folders in 1Password
- Install Toolsmith:
    - Install golang by these instructions: https://golang.org/doc/install 
    - In terminal call `git clone git@github.com:pivotal/smith.git && cd smith && go install`
- Setup Toolsmith environment:
    - Get API_TOKEN searching “toolsmiths-api-token” in 1Password.
    - To see all claimed ToolSmiths environments call:
`TOOLSMITHS_API_TOKEN=API_TOKEN ./smith list`
f.e the API_TOKEN could be 972ff286-0252-44c0-87a8-c63c38cca101
    - To see all known pool names, call:
`TOOLSMITHS_API_TOKEN=API_TOKEN ./smith claim`
    - To claim the environment with the specified pool version call the following:
`TOOLSMITHS_API_TOKEN=API_TOKEN ./smith claim -p ANY_POOL_NAME`
f.e the ANY_POOL_NAME could be us_2_12_lts (recommended). In case of some problem with specified POOL_NAME during claim choose another one.
    - To use it as the default environment call:
`export TOOLSMITHS_ENVIROMENT_NAME=ENV_NAME`
    - To get the credentials (username, passwd) for login to Ops Manager call:
`TOOLSMITHS_API_TOKEN= API_TOKEN ./smith om`
f.e after that command you will see in the terminal all the necessary info like the following:
        - `export OM_TARGET=https://pcf.rodered.cf-app.com`
        - `export OM_USERNAME=pivotalcf`
        - `export OM_PASSWORD=some_password` 
    - Renew created smith environment to have it 7 days:
    - ./smith renew -e env_name
- Import tiles into the Ops Manager:
    - Go through the provided URL (`OM_TARGET=https...`)
    - Login to the Ops Manager by using credentials which received after the following command call `TOOLSMITHS_API_TOKEN= API_TOKEN ./smith om `
    - Go to the https://network.pivotal.io/ `SIGN IN` when you already have an account for it, otherwise click on the `JOIN` button and create a new one and fill all necessary information, after signing in search products (for example Metric Store) choose realise and downland Metric Store and App Metrics tiles.
    - Go back to Ops Manager ->  Click “Import Product” and import those files which downloaded earlier for metric-store and app-metrics.
    - Open “INSTALLATION DASHBOARD” and press “+” from the upper left side for two tiles. If you see which one has orange color, it indicates that additional configuration for the product tile is required before deployment. Click the product tile to complete its configuration. Add AZs and Networks and save:
        - Under “Place singleton jobs in“ - select last one
        - Under “Balance other jobs in” - select all checkboxes then choose Network
    - Go to “Review Pending Changes” – unselect all remaining without those which are imported (For our case: metric-store and app-metrics) and press the “APPLY CHANGES” button.
    - Get the environment from App Metrics and append env_name to the metrics.sys (for example metrics.sys.mellowapricot.cf-app.com) and go through this path.
        - Go to Ops Manager-> “INSTALLATION DASHBOARD” and click on “Small Footprint VMware Tanzu Application Service”
        - Search “credentials” then “admin” and click on it for getting login and password

   #   This instruction work for environment which was created via smith command from terminal
      * Get deployment name and ssh on the VM of the specific deployment
      * cd ~/go/bin
      * export TOOLSMITHS_API_TOKEN=972ff286-0252-44c0-87a8-c63c38cca101
      * ./smith bosh -e env-name
      * export all thing which prompted in terminal after ./smith bosh -e env-name command
      * bosh ds - to get deployment names (one deployment represents a single tile and can contain multiple VMs)
      * For example: bosh -d appMetrics-d09928f5155d383ac3fb vms -to get all vms for appMetrics-d09928f5155d383ac3fb deployment
      * For example : bosh -d appMetrics-d09928f5155d383ac3fb ssh log-store-vms/0aa4bb29-5ff3-4d84-95b8-dbbcf5abed6c    (this command is shh on the on of the log store vm of appMetrics-d09928f5155d383ac3fb deployment

- **__Note:__** For more details about key features of the Ops Manager interface you can find [here](https://docs.pivotal.io/ops-manager/2-10/pcf-interface.html#installation-dashboard)
- **__Note:__** Run smith --help for information about the command line options or check out the examples.


***
The second way of creating a custom environment is via toolsmith on GCP where also described how ssh on it locally

[Create-toolsmith-environment-in-GCP-and-ssh-locally-by-GCP](https://github.com/pivotal-cf/TAS-LTS/wiki/Create-toolsmith-environment-in-GCP-and-ssh-locally-by-GCP)