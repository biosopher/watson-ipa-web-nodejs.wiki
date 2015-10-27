### Get Access Credentials for Your Dialog Service Instance
The following command will display access credentials for the Dialog service.  Replace `<application_name>` with your application's name.
```
cf env <application_name>
```
The output will look similar to this:
```
{
 "VCAP_SERVICES": {
  "dialog": [
   {
    "credentials": {
     "password": "HGHglThMFjUH",
     "url": "https://gateway.watsonplatform.net/dialog/api",
     "username": "eb78e217-69c2-461c-b722-fae7f65efb04"
    },
    "label": "dialog",
    "name": "ipa-dialog_service",
    "plan": "standard",
    "tags": [
     "watson",
     "ibm_created",
     "ibm_dedicated_public"
    ]
   }
  ],
  "natural_language_classifier": [
   {
    "credentials": {
     "password": "cAUVlR5e2O3J",
     "url": "https://gateway.watsonplatform.net/natural-language-classifier/api",
     "username": "0e7bc536-f63c-4174-b44d-27a5dbb28d20"
    },
    "label": "natural_language_classifier",
    "name": "ipa-natural_language_classifier_service",
    "plan": "standard",
    "tags": [
     "watson",
     "ibm_created",
     "ibm_dedicated_public"
    ]
   }
  ]
 }
}

{
 "VCAP_APPLICATION": {
  "application_name": "<application_name>",
  "application_uris": [
   "<application_name>.mybluemix.net"
  ],
  "application_version": "0ab29130-3118-40aa-96f1-fa69da69e316",
  "limits": {
   "disk": 1024,
   "fds": 16384,
   "mem": 128
  },
  "name": "<application_name>",
  "space_id": "433a3902-f6fb-4c34-9819-1ff92f58579a",
  "space_name": "dev",
  "uris": [
   "<application_name>.mybluemix.net"
  ],
  "users": null,
  "version": "0ab29130-3118-40aa-96f1-fa69da69e316"
 }
}
```
### Upload the Watson Dialog File
Next, We push our dialog file to the Dialog service bound to the app. The dialog file for this application is packaged with the project at [/dialogs/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialogs/ipa-v1.xml). Use the following command to upload this file to Bluemix. 
```
curl -X POST -F "file=@dialogs/ipa-v1.xml" -F "name=ipa_demo" https://gateway.watsonplatform.net/dialog/api/v1/dialogs -u "<username>:<password>"
```
Adjust the path to your dialog file as necessary.  Replace `<username>` and `<password>` with the `username` and `password` credentials for the Dialog service from the prior step..

_**Note:** Do not forget the @ symbol after the equals sign in the `file=@dialogs/ipa-v1.xml` parameter._

If the upload is successful, you will get a response which looks like the following.
```
{"dialog_id": "4ff28b26-63ef-492f-902d-86a467f50040"}
```
### How to View all Dialog Files on Your Dialog Service
To view all the dialog files uploaded to your service, use this command:
```
curl -X GET https://gateway.watsonplatform.net/dialog/api/v1/dialogs -u "<username>:<password>"
```
The response with available dialogs looks like the following:
```
{"dialogs":[{"name":"ipa_demo", "dialog_id":"3d19efa8-4ba6-4ab4-a9a7-9e531c283935"}]}
```

### How does IBM's Watson Dialog XML Work
I hope to come back and write a detailed explanation of the dialog.xml file.  To get started though, walk through  the [Watson Dialog tutorial](https://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/doc/dialog/tutorial_advanced.shtml) and also review the [various XML elements in the dialog XML schema](https://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/doc/dialog/layout_layout.shtml). 