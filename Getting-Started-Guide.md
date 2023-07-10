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
- Import tiles into the Ops Manager:
    - Go through the provided URL (`OM_TARGET=https...`)
    - Login to the Ops Manager by using credentials mentioned in point 5.e
    - Go to the https://network.pivotal.io/ `SIGN IN` when you already have an account for it, otherwise click on the `JOIN` button and create a new one and fill all necessary information, after signing in search products (for example Metric Store) choose realise and downland Metric Store and App Metrics tiles.
    - Go back to Ops Manager ->  Click “Import Product” and import those files which downloaded earlier for metric-store and app-metrics.
    - Open “INSTALLATION DASHBOARD” and press “+” from the upper left side for two tiles. If you see which one has orange color, it indicates that additional configuration for the product tile is required before deployment. Click the product tile to complete its configuration. Add AZs and Networks and save:
        - Under “Place singleton jobs in“ - select last one
        - Under “Balance other jobs in” - select all checkboxes then choose Network
    - Go to “Review Pending Changes” – unselect all remaining without those which are imported (For our case: metric-store and app-metrics) and press the “APPLY CHANGES” button.
    - Get the environment from App Metrics and append env_name to the metrics.sys (for example metrics.sys.mellowapricot.cf-app.com) and go through this path.
        - Go to Ops Manager-> “INSTALLATION DASHBOARD” and click on “Small Footprint VMware Tanzu Application Service”
        - Search “credentials” then “admin” and click on it for getting login and password
- Renew created smith environment to have it 7 days:
    - ./smith renew -e env_name
- **__Note:__** For more details about key features of the Ops Manager interface you can find [here](https://docs.pivotal.io/ops-manager/2-10/pcf-interface.html#installation-dashboard)
- **__Note:__** Run smith --help for information about the command line options or check out the examples.
