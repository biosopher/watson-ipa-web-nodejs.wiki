#### What Will You Build Next?
Here are various additions you could make to the IPA demo.

#### 1. Add Support for Sending a Text Message
This function is identical to the already supported action of sending a text message.  The only difference is in the words supported in the Watson Dialog XML and in the NLC training. 

- Send a text message to *.
- Please send a message *.
- Can you send a message to *.

A) Create your own training rows in the NLC training file [nlc/ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv).  This means create a new intent class (column 2): e.g. action-sms-send.

B) Delete the old classifier and create a new NLC classifier using your udpated [nlc/ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv).

C) Update the Watson Dialog XML [dialog/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialog/ipa-v1.xml) to support text messages.

D) Delete the old dialog file from the Dialog service and upload your updated Dialog XML [dialog/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialog/ipa-v1.xml).

#### 2. Add Support for Map Directions
The challenge here is to detect a location entity.  This could be the name of a business (Peets Coffee), location in the user's phone books (Kelly's house), or an address (425 Market St, San Francisco).  

- Navigate to *
- Directions to *
- Find directions to *

A) Create your own training rows in the NLC training file [nlc/ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv).  The first question in doing this is whether each of these map request types is a unique NLC intent class or should be grouped under one: e.g. action-map-directions (column 2 of training rows).

B) Delete the old classifier and create a new NLC classifier using your udpated [nlc/ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv).

C) Decide whether you need to use Dialog or not. If so delete the old dialog file and update the Watson Dialog XML [dialog/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialog/ipa-v1.xml) to support map directions.

#### 3. Add Support for Location Recommendations
The challenge here is to detect a location entity.  This could be the name of a business (Peets Coffee), location in the user's phone books (Kelly's house), or an address (425 Market St, San Francisco).  

- Where's the nearest *
- Show me recommendations for *
- Where's the best place to get *
- Where's the closest *

A) Create your own training rows in the NLC training file [nlc/ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv).  The first question in doing this is whether each of these map request types is a unique NLC intent class or should be grouped under one: e.g. action-map-directions (column 2 of training rows).

B) Delete the old classifier and create a new NLC classifier using your udpated [nlc/ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv).

C) Update the Watson Dialog XML [dialog/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialog/ipa-v1.xml) to support text messages.

D) Delete the old dialog file from the Dialog service and upload your updated Dialog XML [dialog/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialog/ipa-v1.xml).
