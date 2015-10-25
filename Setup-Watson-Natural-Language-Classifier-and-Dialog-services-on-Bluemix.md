### Setup Bluemix and Cloud Foundry
1. You need a Bluemix account. If you don't have one, [sign up](https://apps.admin.ibmcloud.com/manage/trial/bluemix.html).

2. Download and install the [Cloud-foundry CLI tool](https://github.com/cloudfoundry/cli) if you haven't already.

3. Edit the [manifest.yml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/manifest.yml) file and change `<application-name>` to something unique. The name you use determines the URL of your application. For example, `<application-name>.mybluemix.net`.
```
applications:
- services:
  - natural-language-classifier-service
  name: <application-name>
  command: node app.js
  path: .
  memory: 128M
```
4. Connect to Bluemix with the command line tool.  
```
$ cf api https://api.ng.bluemix.net
$ cf login -u <your user ID>
```

### Create the Natural Language Classifier service in Bluemix.
```
$ cf create-service natural_language_classifier free natural-language-classifier-service
```

6. Update the [app.js](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/app.js) file with the classifier id in the response from the API when you create the classifier.

7. Update the [app.js](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/app.js) file with the classifier id in the response from the API when you create the classifier. 
```
$ cf push
```
For more details about developing applications that use Watson Developer Cloud services in Bluemix, see [Getting started with Watson Developer Cloud and Bluemix](http://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/doc/getting_started/).

8. To get the app to respond to input, you need to train the classifier. For information about how to train with the sample data, see the tutorial.

### Create the Dialog service in Bluemix.


