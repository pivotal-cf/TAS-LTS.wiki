0.   `cf install-plugin -r CF-Community "metric-registrar"`
1.   `git clone https://github.com/pivotal-cf/metric-registrar-examples.git`
2.   `cd metric-registrar-example/java-spring-security`
3.   build jar
4.   `cf login -a "your_environment_url" --skip-ssl-validation`
	(your environment login necessary credentials)
5.   select some already existing org and space.
6.   `cf push -p "path_to_your_jarfile/your_jarfile_name.jar" your-app-name-in-appmetrics`
7.   `cf register-metrics-endpoint your-pushed-app-name /simple`
8.   `cf register-metrics-endpoint your-pushed-app-name /high_latency`
9.   `cf register-metrics-endpoint your-pushed-app-name custom_metric`
10.  `cf register-metrics-endpoint your-pushed-app-name /actuator/prometheus`
11.  go to "your_environment_url" use same username and pass which you used to log in from terminal
12.  in the search line you will find your app under the name you pushed instead of "your-app-name-in-appmetrics".
13.  select that app, in opened page in top right side you will see some link, click on it, you will see the app with buttons.
Links:

[Link to your environment creation steps](https://github.com/pivotal-cf/TAS-LTS/wiki/Curriculum---OpsMan-and-Tiles)

Notes:

(4th and 11th steps). URLs of those are working now but can/would be changed, see ToDo.