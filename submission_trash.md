## Executive Summary
1) Which API did you choose?
* I chose [languagelayer](https://languagelayer.com) API .
2) Why did you choose that API?
* I used it because it has simple usage and a well-written documentation.
3) Briefly explain the details of the chosen API.
* The api provides language detection of a sentence or a bunch of sentence. It returns language code, language name, confidence level, probability and the reliability of the response.
4) What were the details of your task?
* I am supposed to implement the 'languagedetection' functionality API of our project. I used languagelayer API for that purpose. We decided to use the Django framework so I used Python to get the response from the languagelayer API.
5) What functionalities do your API provide?
* It detects the language of the given sentence and simply returns a json file which includes language code,name,percentage and reliable_result.
6) What were the challenges you met during implementation?
* This was the first time I've been developing an web application. I've never been developed or used an API before this assignment. It was a bit difficult because I started from scratch but it was an opportunity because I learned a lot things from this assignment and I think that it will be useful in the future.

## Review the code of other team members
* I commented on [afgedemenli](https://github.com/afgedemenli)'s pull request [#111](https://github.com/bounswe/bounswe2019group9/pull/111) . I saw there that testing structure is not deterministic. The test written by afgedemenli was testing the returned json object. But due to the nature of the used API - which returns random word for each day -  the test works only for that day. I stated there that if we check the status code of the response, the test will be deterministic and we don't need to update the test everyday.
* I also made comments to [corupta](https://github.com/corupta)'s  [#93](https://github.com/bounswe/bounswe2019group9/pull/93#) which was the skeleton of our project. I simply thanked him for his effort.
* Finally, [aliramazanmert](https://github.com/aliramazanmert)'s  [#112](https://github.com/bounswe/bounswe2019group9/pull/112#)  was the last comment I made. I proposed longer sentences for testing because it was testing simple words like 'hello','hola'. But my suggestion won't make significant difference in testing strategy. Maybe testing the status code will work for this API ,too.
* [corupta](https://github.com/corupta) had commented on my pull request. He stated that the front-end part was missing. At that that I couldn't wrote the front-end part. Following days, I will try to add a simple UI.

## Unit Tests
* At first I tested the API for English language. My example sentence was "I like eating apples while I am reading a book". And I compared the result which I obtained from the API which I used, and the API implemented in my code. The expected response was 
~~~
{"success":True,"results":[{"language_code":"en","language_name":"English","probability":26.034473983937758,"percentage":100,"reliable_result":True}]}
~~~
* After that I tested the API for German language and repeated same steps. My sample sentence was "Mein name ist Ibrahim und ich bin fünfzehn jahre alt". The expected response was 
~~~
{"success":True,"results":[{"language_code":"de","language_name":"German","probability":27.5519990100764,"percentage":100,"reliable_result":False}]}
~~~
* After that I tested the API for Spanish language and repeated same steps. My sample sentence was "Sus condenas largas y absurdas fueron fruto de la venganza y la mentira.". The expected response was 
~~~
{"success":True,"results":[{"language_code":"es","language_name":"Spanish","probability":39.57666261978607,"percentage":100,"reliable_result":True}]}
~~~

## Pull Requests
First I created a branch called "detectionapi" . I added my API code and pushed everything to that branch. After that I created a pull request to merge my branch to master and requested review from my teammates. After getting reviews and approvals , I merged the branch to the master. 
## Issues

| Issue Number| Prerequisite |  
|  -: | :---|
| [#91](https://github.com/bounswe/bounswe2019group9/issues/91)| The main issue assigned to me. It simply denotes that I will develop the language detection API. 
 |[#78](https://github.com/bounswe/bounswe2019group9/issues/78) | About reading REST specification which will help all of us to understand the context.|

* Note: I haven't created new issues regarding to everything I have during implementation (e.g. bug fix,testing,documentation). 
## API Documentation

Usage : 

~~~
/detect/I like apples and oranges.
~~~

Output :

~~~
{"language_code": "en", "language_name": "English", "percentage": 100, "reliable_result": true}
~~~

## language_code 

Returns the 2-digit language code for the respective language.

## language_name

Returns the language name for the respective language.

## percentage

Returns a percentage value (0-100%) in order to put in perspective the API's confidence about the respective language match and present the confidence margin between multiple matches.

## reliable_result 

Returns true or false depending on whether or not the API is completely confident about the main match.