- From `…/log-store-release/envs/creede` run credhub api to connect CredHub
- The `credhub export` will show all credentials, it would be good to keep them in file to review expiration dates
- To regenerate all certificates use the following script by giving output from the 2nd step as an input `<output_file_from_creede_export>`
    - <pre><code>for crt in `awk '/type: certificate/ {print curr} {curr=$3}' <output_file_from_creede_export>`; 
      do credhub regenerate -n $crt ; done
      </pre></code>
- Remove all cf related VMs:
    - `bosh delete-deployment -d cf`
- Then recreate cf deployment via the following pipeline job: 
    - Run `creede-cf-deploy` job from [runway pipeline](https://runway-ci.eng.vmware.com/teams/tanzu-log-store/pipelines/log-store)
- The `app-log-store` deployment also will need recreation, which is actually done in `deploy-creeds` job, (the no-op commit will be fine)
