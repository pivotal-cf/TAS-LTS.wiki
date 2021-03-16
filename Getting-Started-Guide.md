- [[Curriculum]] > [[Getting Started Guide]]
- 
- Create Account in LastPass:
    - Go to https://www.lastpass.com/
    - Press “Get LastPass Free” button on the top right.
    - In the “Create an account” section add your official VMWare email, add and confirm your “Master Password” and press “Sign Up – It’s Free” button. 
- Download and install “LastPass Mac App” (Optional):
    - Go to https://lastpass.com/misc_download2.php and download “LastPass Mac App”
- Create HelpNow Ticket for getting access to the necessary LastPass folders:
    - Go to https://help.vmware.com/user/#/ 
    - Press “Create General Ticket”
    - Add the following into the description and press “submit”: 
“Need access to the "Shared-CF- Log Cache (Pivotal ONLY)" folder. Need access to the "Shared-PCF Metrics" folder.”
- Install Toolsmith:
    - Install golang by these instructions: https://golang.org/doc/install 
    - In terminal call `git clone git@github.com:pivotal/smith.git && cd smith && go install`
- Setup Toolsmith environment:
    - Get API_TOKEN searching “toolsmiths-api-token” in LastPass.
    - To see all claimed ToolSmiths environments call:
`TOOLSMITHS_API_TOKEN=API_TOKEN ./smith list`
f.e the API_TOKEN could be 0c60a5d3-e1ee-496d-81d9-3f17470444f8
    - To see all environment names, call:
`TOOLSMITHS_API_TOKEN=API_TOKEN ./smith claim`
    - To claim environment with the specified version call:
`TOOLSMITHS_API_TOKEN=API_TOKEN ./smith claim -p ENV_NAME`
f.e the ENV_NAME could be us_2_7_lts (recommended)
    - To use it as default environment call:
`export TOOLSMITHS_ENVIROMENT_NAME=ENV_NAME`
    - To get the credentials (username, passwd) for login to Ops Manager call:
`TOOLSMITHS_API_TOKEN= API_TOKEN ./smith om`
f.e 
        - `export OM_TARGET=https://pcf.rodered.cf-app.com`
        - `export OM_USERNAME=pivotalcf`
        - `export OM_PASSWORD=some_password` 
- Import tiles into the Ops Manager:
    - Go through the provided URL (`OM_TARGET=https...`)
    - Login to the Ops Manager by using credentials mentioned in point 5.e
    - Go to the https://network.pivotal.io/ search products (for example Metric Store) choose realise and downland.
    - Download App Metrics from https://console.cloud.google.com/
        - Click Select project->appwatch
        - From the left side choose Storage.
        - Go to https://concourse.cf-denver.com/teams/healthwatch/pipelines/catalyst, from the menu bar choose healthwatch -> catalyst, then click tested product and click on first and get postfix of app-metrics… from URL.
        - Go back to google console, choose catalyst-app to find a name which received from the concourse and downland it.
    - Go back to Ops Manager ->  Click “Import Product” and import those files which downloaded earlier for metric-store and app-metrics (for app-metrics unzip file, right click->Get Info->and remove zip extension until app-metrics…).
    - Open “INSTALLATION DASHBOARD” and press “+” from the upper left side for two tiles. If you see which one has orange color, it indicates that additional configuration for the product tile is required before deployment. Click the product tile to complete its configuration. Add AZs and Networks and save:
        - Under “Place singleton jobs in“ - select last one
        - Under “Balance other jobs in” - select all checkboxes then choose Network
    - Go to “Review Pending Changes” – unselect all remaining without those which are imported (For our case: metric-store and app-metrics) and press the “APPLY CHANGES” button.
    - Get the environment from App Metrics and append env_name to the metrics.sys (for example metrics.sys.mellowapricot.cf-app.com) and go through this path.
        - Go to Ops Manager-> “INSTALLATION DASHBOARD” and click on “Small Footprint VMware Tanzu Application Service”
        - Search “credentials” then “admin” and click on it for getting login and password
- **__Note:__** For more details about key features of the Ops Manager interface you can find here .
- **__Note:__** Run smith --help for information about the command line options or check out the examples.
