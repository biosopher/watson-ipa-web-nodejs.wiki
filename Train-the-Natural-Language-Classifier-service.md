![](wiki/media/train_classifier.png)

####1. Train Your Natural Language Classifier service
To get the app to classify the user's text input, we first need to train an NLC classifier. We'll do this using [ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv) which contains the user text examples mapped to predefined classes.

a) `cd` to the root directory of your project where we'll issue the following cURL command to call the POST /classifiers/ method which uploads the training data and creates the classifier.

b) Obtain your NLC service credentials by following these [steps to display Bluemix service credentials from the command line](https://github.com/biosopher/watson-ipa-web-nodejs/wiki/Obtaining-Service-Credentials-from-the-Command-Line) or by going through the Bluemix admin tool.

c) Replace `<username>` and `<password>` with the service credentials you from the previous section when you created your NLC service instance.
```
$ curl -i -u "<username>:<password>" \
-F training_data=@nlc/ipa-web-nlc_training.csv \
-F training_metadata="{\"language\":\"en\",\"name\":\"demo_ipa\"}" \
"https://gateway.watsonplatform.net/natural-language-classifier/api/v1/classifiers"
```
The response includes a new classifier ID and status. For example:
```
{
"name": "demo_ipa",
"language": "en",
"status": "Training",
"url": "https://gateway.watsonplatform.net/natural-language-classifier/api/v1/classifiers/10D41B-nlc-1",
"classifier_id": "10D41B-nlc-1",
"created": "2015-05-28T18:01:57.393Z",
"status_description": "The classifier instance is in its training phase, not yet ready to accept classify requests"
}
```
####2. Wait for Training to Complete
Training begins immediately but must finish before you can query the classifier. Check the training status periodically until you see a status of `Available`. With this sample data, training takes about 6 minutes:

Issue a `GET /classifiers/{classifier_id}` call to retrieve the status of the classifier. In the following example, replace `<username>`, `<password>`, and `<classifier_id>` with your information:
```
$ curl -i -u "<username>:<password>" \
"https://gateway.watsonplatform.net/natural-language-classifier/api/v1/classifiers/<classifier_id>"
```
Once the classifier is trained, you will see something like this:
```
{
  "classifier_id" : "98A37Cx3-nlc-195",
  "name" : "demo_ipa",
  "language" : "en",
  "created" : "2015-10-27T17:50:04.122Z",
  "url" : "https://gateway.watsonplatform.net/natural-language-classifier/api/v1/classifiers/98A37Cx3-nlc-195",
  "status" : "Available",
  "status_description" : "The classifier instance is now available and is ready to take classifier requests."
}
```
####3. Testing Your Classifier from the Command Line
Now that the classifier is trained, you can query it.

Classify some weather-related questions to review how your newly trained classifier responds. Here is an example call. Replace `{username}`, `{password}`, and `{classifier_id}` with your information: 
```
$ curl -G -u "{username}:{password}" \
"https://gateway.watsonplatform.net/natural-language-classifier/api/v1/classifiers/{classifier_id}/classify" \
--data-urlencode "text=Please schedule a meeting with Sue at 5pm tomorrow"
```
The API returns a response that includes the name of class for which the classifier has the highest confidence. Other class-confidence pairs are listed in descending order of confidence:
```
{
      "classifier_id": "98A37Cx3-nlc-195",
      "url": "https://gateway.watsonplatform.net/natural-language-classifier/api/v1",
      "text": "Please schedule a meeting with Sue at 5pm tomorrow",
      "top_class": "action-meeting-create",
      "classes": [
          {
              "class_name": "action-meeting-create",
              "confidence": 0.9998201258549781
          },
          {
              "class_name": "action-email-create",
              "confidence": 0.00017987414502176904
          }
      ]
}
```
The confidence value represents a percentage, and higher values represent higher confidences. The response includes up to 10 classes.  So for example, if you have 10 or fewer classes in your training data, the sum of all confidence values is 100%.  Review the top class for the questions to see how the classifier is predicting them.

Here are some other sample questions to classify:
* Schedule a meeting
* Arrange a meeting at 5p
* Make a meeting with Sue
* I want to meet at 5pm with John

For information on training classifiers, see the [NLC training tutorial](http://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/doc/nl-classifier/get_start.shtml).

**Viewing All Classifiers**

Run this command to view all classifiers. Replacing `<username>` and `<password>` with your own. 
```
curl -X GET https://gateway.watsonplatform.net/natural-language-classifier/api/v1/classifiers -u "<username>:<password>"
```
**Deleting a Classifier**

To delete a classifier, run this command after replacing `<classifier_id>` for the appropriate classifier along replacing these `<username>` and `<password>` with your. 
```
curl -X DELETE https://gateway.watsonplatform.net/natural-language-classifier/api/v1/classifiers/<classifier_id> -u "<username>:<password>"
```
#####Explore the NLC's REST APIs

Review [the Natural Language Classifier's REST APIs](https://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/natural-language-classifier/api/v1/).  We also have a [Swagger version of the the NLC API](https://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/apis#!/natural-language-classifier).  There are many more options to explore.

####4. Update Project with the Classifer
Update the [app.js](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/app.js) file with the classifier id in the response from the API when you create the classifier. 

Push the updated files to Bluemix.
```
$ cf push
```
###5. Almost there!
If you tried connecting to the app now, you'd get error as we still need to upload a Watson Dialog file to the Dialog service.  So let's [setup the Watson Dialog service](https://github.com/biosopher/watson-ipa-web-nodejs/wiki/Configure-your-Dialog-service-with-IBM's-Dialog-XML).