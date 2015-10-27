### View your app on bluemix
Navigate to your app using `http://{application_name}.mybluemix.net`. Replace `{application_name}` with your app's name.

### View App Logs on Bluemix
* The main source of troubleshooting and recovery information is the Bluemix log. To view the log, run the following command:
```
$ cf logs <application-name> --recent
```