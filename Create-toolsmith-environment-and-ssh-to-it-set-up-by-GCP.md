# **Create Custom Environment**
* Click on [create_custom_environment](https://environments.toolsmiths.cf-app.com/create_custom_environment#:~:text=Create%20Custom%20Environment-,Create%20PAS%20on%20GCP,-Create%20PKS%20on)
* Paste the GCP Service Account Key in the appropriate field on the right side of the page, f.e in the `1Password` search `appwatch service account key` notes in the `AOA-Legacy` folder. It will create a new environment in the GCP under appwatch project. Under which project will be created the new environment depends on the service account key.
* Choose `GCP Region` as `Central US`
* Click on the `Validate` button
* Choose `PCF Version`. Prefer to use the Latest version.
* Type your VMware email in the `Team Email` field then click on Create button
* After `Create` you should be receiving a message sent to the specified email which contains all the necessary metadata to access a new environment. When environment creation jobs are completed you will notify by email.

# ssh to the newly created environment by using provided metadata and GCP

## To ssh locally do the following steps

1. Generate a public key:

*** sudo ssh-keygen -t rsa -f /var/folders/id_rsa -C myeghiazarya@vmware.com -b 2048

 add it in the [GCP](https://console.cloud.google.com/home/dashboard?project=pcf-metrics-den-appwatch) appwatch project -> Compute Engine -> Metadata section
Run the following command from terminal:
1. sudo ssh-keygen -t rsa -f /var/folders/id_rsa -C myeghiazarya@vmware.com -b 2048
2. pbcopy < id_rsa.pub (after copy paste it under ssh keys in  Compute Engine -> Metadata section)
3. gcloud compute ssh --zone "us-central1-f" "colfax-ops-manager"  --tunnel-through-iap --project "pcf-metrics-den-appwatch"
4. cat /var/tempest/workspaces/default/root_ca_certificate
5. copy root_ca_certificate and paste it to the /var/folders/cert