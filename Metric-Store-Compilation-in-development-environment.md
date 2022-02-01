### How to compile Metric Store without release in the testing environment?
We have 2 types of testing environments.
1. smith
2. [PCF](https://environments.toolsmiths.cf-app.com/)

For updating binary code we need to ssh VMS in Metric Store and update binary code.

  ##### Smith environment.
  - In smith environment for allowing to have an access bosh env we should get the smith env name for example
  by running `smith list` and getting the corresponding name.
  Then set up the config is bosh.
    ```
    smith bosh [env-name] 
    ```
  - Then we already can get the bosh environments configs.
    ```
    smith bosh 
    ```
  - Copy and Paste in the terminal.

  ##### PCF environment.
  - For the PCF environment by logging `pcf-target [env-name]` we can get a bosh env configs by this command
    ```
    bosh env 
    ```
  - Copy and Paste in the terminal.

### SSH to Metric Store VM
- Next step is to SSH in one of VM in Metric Store.  
  ```
  bosh deployments
  ```
- From this command, we should get the deployment name. e.g. it can looks like `metric-store-2968186e5fc338b2ad08`
This command shows only all Metric Store VMS. 
  ```
  bosh -d [deployment-name] vms
  ```
- After having VMs info we can SSH each VM that we want 

  ```
  bosh -d [deployment-name] ssh [metric-store-VM-Type]
  ```

### Compiling Metric-Store module and adding in VM
- Our VMs works in Linux platform and for able to correctly run executable we should combine in for the same 
platform config.
That's why our compile code looks like
  ```
  env GOOS=linux GOARCH=amd64 go build -mod=vendor -o ./[executable-name(e.g. metric-store)] /[metric-store-release-project-path]/src/cmd/metric-store
  ```
- For adding metric-store executable in VM, we should use `scp` operation.
  ```
  bosh -d [deployment-name] scp /[metric-store-release-project-path]/metric-store  [metric-store-vm-type]:/tmp/
  ```
  
### Update metric-store executable file
- Some operations need to have a sudo permission
  ```
  sudo -i
  ```
- Metric Store executable file stores in `/var/vcap/packages/metric-store` path with the name of `metric-store`.
Let's update this file by using our metric-store executable file which we added in tmp folder.
 ```
  mv /tmp/metric-store /var/vcap/packages/metric-store/metric-store 
```
- Then we need to restart Metric Store, to have our changes.
  ```
  monit restart metric-store
  ```
- To be sure our changes have succeeded we can look metric-store logs.
```
tail -f /var/vcap/data/sys/log/metric-store/metric-store.stderr.log
```

Or we can also run those commands together.
```
mv /tmp/metric-store /var/vcap/packages/metric-store/metric-store ; monit restart metric-store; tail -f /var/vcap/data/sys/log/metric-store/metric-store.stderr.log
```