### View App Logs on Bluemix
* The main source of troubleshooting and recovery information is the Bluemix log. To view the log, run the following command:
```
$ cf logs <application-name> --recent
```

### Invalid Credentials
If you see this error, you likely did not enter your service credentials properly.

![](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/wiki/media/error-invalid_credentials.png)
 
* For more details about the services, see the documentation for the [Natural Language Classifier](https://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/doc/nl-classifier/) and [Dialog Service](https://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/doc/dialog/).


