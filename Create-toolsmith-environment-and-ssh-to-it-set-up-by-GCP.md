# **Create Custom Environment**
* Click on [create_custom_environment](https://environments.toolsmiths.cf-app.com/create_custom_environment#:~:text=Create%20Custom%20Environment-,Create%20PAS%20on%20GCP,-Create%20PKS%20on)
* Paste the GCP Service Account Key in the appropriate field on the right side of the page, f.e in the `1Password` search `appwatch service account key` notes in the `AOA-Legacy` folder. It will create a new environment in the GCP under appwatch project. Under which project will be created the new environment depends on the service account key.
* Choose `GCP Region` as `Central US`
* Click on the `Validate` button
* Choose `PCF Version`. Prefer to use the Latest version.
* Type your VMware email in the `Team Email` field then click on Create button
* After `Create` you should be receiving a message sent to the specified email which contains all the necessary metadata to access a new environment. When environment creation jobs are completed you will notify by email.

# ssh to the newly created environment by using provided metadata and GCP

* 