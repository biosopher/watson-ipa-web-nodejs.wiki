### Push to Bluemix
Run the following command to push the application:
```
cf push
```
**Get an Error?**
If you didn't create your NLC service properly, you'll see this.
```
Could not find service ipa-natural_language_classifier_service to bind to <application_name>
```
Or if you didn't create your Dialog service properly, you'll get this.
```
Could not find service ipa-dialog_service to bind to <application_name>
```

### View your app on bluemix
Navigate to your app using `http://{application_name}.mybluemix.net`. Replace `{application_name}` with your app's name.

**Invalid Credentials?**
If you see this error, you likely did not enter your service credentials properly.

![](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/wiki/media/error-invalid_credentials.png)

### View App Logs on Bluemix
* The main source of troubleshooting and recovery information is the Bluemix log. To view the log, run the following command:
```
$ cf logs <application-name> --recent
```