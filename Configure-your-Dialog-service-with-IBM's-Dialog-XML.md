### Configure your Dialog service with IBM's Dialog XML
We will now push our dialog schema to our the Dialog service bound to the app. We can use the credentials we received in the previous step to author a dialog file which contains chat flows. The dialog file for this application is packaged with the project at /movieapp-dialog/src/main/resources/dialog_files/movieapp-dialog-file.xml. Use the following command to upload this file to Bluemix:
```
curl -X POST -F "file=@{dialogFile}" -F "name={dialogName}" https://gateway.watsonplatform.net/dialog-beta/api/v1/dialogs -u "{username}:{password}"
```
where, `dialogFile` is the name of the xml dialog file you wish to upload, `dialogName` is a unique name you give to the dialog you are uploading and, the `username` and `password` are the credentials you obtained in the previous step.
_**Note:** Do not forget the @ symbol before the dialogFile._

If the upload is successful, you will get a response which looks like the following:
```
{"dialog_id": "4ff28b26-63ef-492f-902d-86a467f50040"}
```

### How does IBM's Watson Dialog XML Work
I hope to come back and write a detailed explanation of the dialog.xml file.  To get started though, walk through  the [Watson Dialog tutorial](https://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/doc/dialog/tutorial_advanced.shtml) and also review the [various XML elements in the dialog XML schema](https://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/doc/dialog/layout_layout.shtml). 
