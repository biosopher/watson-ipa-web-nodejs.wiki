#### What Will You Build Next?
Here are various additions you could make to the IPA demo.

#### Add Support for Sending a Text Message
This function is identical to the already supported action of sending a text message.  The only difference is in the words supported in the Watson Dialog XML and in the NLC training.  
1. Create your own lines in the NLC training file [nlc/ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv).  This means create a new intent class (column 2).

2. Delete the old classifier and create a new NLC classifier using your udpated [nlc/ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv).

3. Update the Watson Dialog XML [dialog/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialog/ipa-v1.xml) to support text messages.

4. Delete the old dialog file from the Dialog service and upload your updated Dialog XML [dialog/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialog/ipa-v1.xml).
