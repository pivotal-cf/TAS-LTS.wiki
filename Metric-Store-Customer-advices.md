The main Metrics for getting information dropped points are: 
- `metric_store_ingress_points_total`
- `metric_store_nozzle_egress_points_total`
- `metric_store_nozzle_dropped_points_total`

![Screen Shot 2023-01-24 at 12 22 48](https://user-images.githubusercontent.com/77342893/214244878-24ab1ce0-6121-4009-9977-d811f62af1a4.png)





Before running the Curl command, in the outside VM create the curl-format.txt file and write this in the file this JSON, Run the following command for this approach. 

<pre><code>echo "{\n
"time_redirect": %{time_redirect},\n
"time_namelookup": %{time_namelookup},\n
"time_connect": %{time_connect},\n
"time_appconnect": %{time_appconnect},\n
"time_pretransfer": %{time_pretransfer},\n
"time_starttransfer": %{time_starttransfer},\n
"time_total": %{time_total},\n
"size_request": %{size_request},\n
"size_upload": %{size_upload},\n
"size_download": %{size_download},\n
"size_header": %{size_header}\n
}\n" > curl-format.txt
</pre></code>


[Here](https://discuss.devopscube.com/t/how-to-find-response-time-using-curl-request/436,) are explained the steps it is for getting information about request duration.


And also set those variables 
* export SERVICE_DOMAIN=your account domain
* export sourceId=some application source id(guid)
* "start=1670853000"    //date format should be like this: 10 symbols and finishing tree 0 otherwise will get this type of error `exceeded maximum resolution of 11,000 points per timeseries. Try decreasing the query resolution`  
*   "end=1670939400"

Then run this curl query in the terminal.

<pre><code>curl -k -H  "Authorization: $(cf oauth-token)" -G -v -w "@curl-format.txt" "https://metric-store.$SERVICE_DOMAIN/api/v1/query_range" --data-urlencode "query=cpu{source_id=\"$sourceId\"}" --data-urlencode "start=1670853000" --data-urlencode "end=1670939400" --data-urlencode 'step=60s'</pre></code>


Next, SSH the one of Metric Store VM and run the following commands:
Go to the certs directory:
* cd /var/vcap/jobs/metric-store/config/certs
* create a curl-format.txt file, like the outside VM example, by running the same script.

* export sourceId=some application source id(guid)
<pre><code>curl https://localhost:8080/api/v1/query_range  -v -w "@curl-format.txt"  --data-urlencode "query=cpu{source_id=\"sourceId\"}" --data-urlencode "start=1670853000"   --data-urlencode "end=1670939400" --data-urlencode 'step=60s'  --cacert metric_store_metrics_server_ca.crt --cert metric_store_metrics_client.crt --key metric_store_metrics_client.key -k</pre></code>

where $OAUTH_TOKEN is cf oauth-token result and $CAPI_ADDR_EXTERNAL is should be copied from bpm.yml (/var/vcap/data/jobs/metric-store-cf-auth-proxy/846e6cabee579846dc9bca291555a291dc37860a/config/bpm.yml) and $source_id  can get from App Metrics browser like we do today.

<pre><code>curl -H "Authorization: $OAUTH_TOKEN" -v -w "@curl-format.txt" "$CAPI_ADDR_EXTERNAL/v3/apps/$source_Id"</pre></code>


On each Metric Store VMs run the following commands and send us the outputs:
<pre><code>cd /var/vcap/store/metric-store && du -sh * && ls -la && df -h .
cd /var/vcap/store/metric-store/influxdb && du -sh * && ls -la
cd /var/vcap/store/metric-store/handoff && du -sh * && ls -la
du -sh /var/vcap/store/metric-store/influxdb/data/db/rp/*
du -sh /var/vcap/store/metric-store/influxdb/data/db/*
</pre></code>

Send the output of the following commands on each Metric Store VMs.
<pre><code>cd /var/vcap/jobs/metric-store/config/certs
curl https://localhost:6061/metrics --cacert metric_store_metrics_server_ca.crt --cert metric_store_metrics_client.crt --key metric_store_metrics_client.key -k | grep metric_store_nozzle
curl https://localhost:6060/metrics --cacert metric_store_metrics_server_ca.crt --cert metric_store_metrics_client.crt --key metric_store_metrics_client.key -k | grep metric_store 
curl https://localhost:6065/metrics --cacert metric_store_metrics_server_ca.crt --cert metric_store_metrics_client.crt --key metric_store_metrics_client.key -k | grep metric_store_
</pre></code>

Install and run log meta
<pre><code>cf install-plugin -r CF-Community "log-cache"
cf log-meta --source-type application --noise --sort-by rate
</pre></code>