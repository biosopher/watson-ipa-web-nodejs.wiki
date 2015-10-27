### Setup Bluemix and Cloud Foundry
1. You need a Bluemix account. If you don't have one, [sign up](https://apps.admin.ibmcloud.com/manage/trial/bluemix.html).

2. Download and install the [Cloud-foundry CLI tool](https://github.com/cloudfoundry/cli#getting-started) if you haven't already.

3. Edit the [manifest.yml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/manifest.yml) file and change `<application_name>` to something unique. The name you use determines the URL of your application. For example, `<application_name>.mybluemix.net`.
```
declared-services:
  ipa-dialog_service:
    label: dialog
    plan: ecosystem
  ipa-natural_language_classifier_service:
    label: natural_language_classifier
    plan: ecosystem
applications:
- services:
  - ipa-natural_language_classifier_service
  - ipa-dialog_service
  name: <application_name>
  command: node app.js
  path: .
  memory: 128M
```
4. Connect to Bluemix with the command line tool.  
```
$ cf api https://api.ng.bluemix.net
$ cf login -u <your user ID>
```

### Create the Services on Bluemix
1. Create the Natural Language Classifier service
```
$ cf create-service natural_language_classifier standard ipa-natural_language_classifier_service
```
2. Create the Dialog service
```
$ cf create-service dialog standard ipa-dialog_service
```
### Link Services to Your App
Run the following command to push the application and automatically bind the services to it (based on the configuration in the [manifest.yml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/manifest.yml).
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
### Not there yet...!
If you tried connect to the app now, you would get error as we still need to upload a Watson Dialog file to the Dialog service.  But first let's [train a NLC classifier with our user intent classes](https://github.com/biosopher/watson-ipa-web-nodejs/wiki/Train-the-Natural-Language-Classifier-service).