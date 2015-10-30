Here are recommended improvements that you can make to the IPA demo in order to better understand how the Watson NLC and Dialog services work.

##### Exercise: Add Support for Inviting More Than One Person
At present, you can only send emails, SMS, and meeting invites to a single person.  As a start, search [dialog/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialog/ipa-v1.xml) for `var_invite_attendee1`.  Determine how that variable is set and then add support for additional attendee variables.

1) Update the Watson Dialog XML [dialog/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialog/ipa-v1.xml) to support inviting multiple contact.

2) Delete the old dialog file from the Dialog service and upload your updated Dialog XML [dialog/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialog/ipa-v1.xml).

##### Exercise: Add Support for Map Directions
The challenge here is to detect a location entity.  This could be the name of a business (Peets Coffee), location in the user's phone books (Kelly's house), or an address (425 Market St, San Francisco).  

- Navigate to *
- Directions to *
- Find directions to *

1) Create your own training rows in the NLC training file [nlc/ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv).  The first question in doing this is whether each of these map request types is a unique NLC intent class or should be grouped under one: e.g. action-map-directions (column 2 of training rows).

2) Delete the old classifier and create a new NLC classifier using your udpated [nlc/ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv).

3) Decide whether you need to use Dialog or not. If so delete the old dialog file and update the Watson Dialog XML [dialog/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialog/ipa-v1.xml) to support map directions.

##### Exercise: Add Support for Location Recommendations
The challenge here is to detect a location entity.  This could be the name of a business (Peets Coffee), location in the user's phone books (Kelly's house), or an address (425 Market St, San Francisco).  

- Where's the nearest *
- Show me recommendations for *
- Where's the best place to get *
- Where's the closest *

1) Create your own training rows in the NLC training file [nlc/ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv).  The first question in doing this is whether each of these map request types is a unique NLC intent class or should be grouped under one: e.g. action-map-directions (column 2 of training rows).

2) Delete the old classifier and create a new NLC classifier using your udpated [nlc/ipa-web-nlc_training.csv](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/nlc/ipa-web-nlc_training.csv).

3) Decide whether you need to use Dialog or not. If so delete the old dialog file and update the Watson Dialog XML [dialog/ipa-v1.xml](https://github.com/biosopher/watson-ipa-web-nodejs/blob/master/dialog/ipa-v1.xml) to support map directions.