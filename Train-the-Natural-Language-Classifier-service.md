###How to Train the Natural Language Classifier service
To get the app to respond to input, you need to train the classifier. For information about how to train with the sample data, see the [tutorial](http://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/doc/nl-classifier/get_start.shtml).

3. Update the [app.js](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/app.js) file with the classifier id in the response from the API when you create the classifier. 
```
$ cf push
```
For more details about developing applications that use Watson Developer Cloud services in Bluemix, see [Getting started with Watson Developer Cloud and Bluemix](http://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/doc/getting_started/).
