# **Create Custom Environment**
* Click on [create_custom_environment](https://environments.toolsmiths.cf-app.com/create_custom_environment#:~:text=Create%20Custom%20Environment-,Create%20PAS%20on%20GCP,-Create%20PKS%20on)
* Paste the GCP Service Account Key in the appropriate field on the right side of the page, f.e in the `1Password` search `appwatch service account key` notes in the `AOA-Legacy` folder. It will create a new environment in the GCP under the appwatch project. Under which project will be created the new environment depends on the service account key.
* Choose `GCP Region` as `Central US`
* Click on the `Validate` button
* Choose `PCF Version`. Prefer to use the latest version.
* Type your VMware email in the `Team Email` field then click on Create button
* After `Create` you should be receiving a message sent to the specified email which contains all the necessary metadata to access a new environment. When environment creation jobs are completed you will be notified by email.

# ssh to the newly created environment by using provided metadata and GCP

## To ssh locally do the following steps

1. Generate a public key:

*  sudo ssh-keygen -t rsa -f /var/folders/id_rsa -C yourusername@vmware.com -b 2048
*  pbcopy < id_rsa.pub
*  To avoid some error regarding authentication run `sudo chmod 777 id_rsa.pub` `from /var/folders/`
  
1. add generated public key in the [GCP->appwatch project -> Compute Engine -> Metadata section](https://console.cloud.google.com/compute/metadata?referrer=search&hl=en&project=pcf-metrics-den-appwatch&tab=sshkeys) by clicking `Edit` then `Save` after the pasted key.
2. Under the appropriate project (f.e appwatch) search newEnvName-ops-manager choose and navigate the `SSH` button with dropdown icon then choose `View gcloud command` and copy it.
3. Run copied command from the terminal (f.e `gcloud compute ssh --zone "us-central1-f" "colfax-ops-manager"  --tunnel-through-iap --project "pcf-metrics-den-appwatch"`)
4. sudo -i 
4. `cat /var/tempest/workspaces/default/root_ca_certificate`
5. copy `root_ca_certificate` and paste it to the `/var/folders/cert` file then `sudo chmod 777 cert` file.
6. From envName-ops-manager VM which is located in the GCP navigate `External IP address` then copy IP to set as `BOSH_ALL_PROXY` variable's `IPFromGCP` like this: `export BOSH_ALL_PROXY="ssh+socks5://myeghiazarya@35.239.150.70:22?private-key=/var/folders/id_rsa"`
7. For `BOSH_CLIENT_SECRET` value go to the `Ops Manager->Installation Dashboard->Bosh Director tile for GCP` click on the `Credentials` pane and navigate `Bosh Commandline Credentials` then copy BOSH_CLIENT_SECRET var's value for the next steps
8. After the above steps export the following from the terminal to ssh locally, be careful to change all necessary values
     > ` copy and paste in terminal`
>     export BOSH_ENV_NAME=newlyCreatedEnvName
>     export BOSH_CLIENT=ops_manager
>     export BOSH_ENVIRONMENT=10.0.0.5 bosh
>     export BOSH_CLIENT_SECRET=skdfjksj2i3u492r030rlfkp0e 
>     export BOSH_CA_CERT=/var/folders/cert
>     export BOSH_ALL_PROXY="ssh+socks5://YourUsername@IPFromGCP:22?private-key=/var/folders/id_rsa"
>     export CREDHUB_SERVER="${BOSH_ENVIRONMENT}:8844"
>     export CREDHUB_PROXY="${BOSH_ALL_PROXY}"
>     export CREDHUB_CLIENT="${BOSH_CLIENT}"
>     export CREDHUB_SECRET="${BOSH_CLIENT_SECRET}"
>     export CREDHUB_CA_CERT="${BOSH_CA_CERT}"
>     bosh vms

# **Troubleshooting**

Sometimes GCP is not moving Compute Engine->Metadata->SSH keys into newEnv-ops-manager vm's `SSH Keys` section that way user may receive the following error:
 
> Fetching info:
>   Performing request GET 'https://10.0.0.5:25555/info':
>     Performing GET request:
>       Retry: Get "https://10.0.0.5:25555/info": Creating SOCKS5 dialer: get host key: ssh: handshake failed: ssh: unable to authenticate, attempted methods [none publickey], no supported methods remain

> Exit code 1

To fix it need to manually copy `id_rsa.pub` key into newenv-ops-manager vm's `SSH Keys` section by clicking `EDIT` `ADD ITEM` then `SAVE` 

# Second way to ssh VMs from the ops-manager VM, which is faster.

In some cases, you might need to log in before executing certain gcloud specific commands for the first time. After running the `gcloud auth login mailto:user@example.com` command, if you receive an error similar to the following, simply ignore it and proceed.

-> `gcloud auth login sboyajyan@vmware.com`

`Error in sitecustomize; set PYTHONVERBOSE for traceback:`
`NameError: name 'new_prefix' is not defined`
`WARNING: Re-using locally stored credentials for [sboyajyan@vmware.com]. To fetch new credentials, re-run the command with the `--force` flag.`

1. Just run the command copied from GCP (f.e `gcloud compute ssh --zone "us-central1-f" "colfax-ops-manager"  --tunnel-through-iap --project "pcf-metrics-den-appwatch"`)
2. `sudo -i`
3. > export the following after changing necessary values like the above steps described under 3 and 7 points:  
>     export BOSH_ENV_NAME=newEnvName
>     export BOSH_CLIENT=ops_manager
>     export BOSH_ENVIRONMENT=10.0.0.5 bosh
>     export BOSH_CLIENT_SECRET=R-hsqGxO0_s6CivYw5AuA4C3Wx6uqyzr
>     export BOSH_CA_CERT=/var/tempest/workspaces/default/root_ca_certificate