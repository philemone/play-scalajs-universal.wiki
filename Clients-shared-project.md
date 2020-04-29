## Clients shared project

This project is used to share parts of code between clients applications such as:
* API Service
* Shared components (used in both applications)
* Facades 
* Any other informations we want to declare in both client projects

API Client object used in both clients is called `AjaxApiClient` and it is extended by `autowire.Client`.

In this project I used [boopickle](https://github.com/suzaku-io/boopickle) as serialization tool for transferred data rather than [upickle](https://github.com/lihaoyi/upickle) used in official autowire documentation, it is more personal choice (I liked it better) rather than better/wrong software battle (_that would be something_)  

`AjaxApiClient` is responsible for creating POST request and to get response from server. 


This part of project contains also examples of facades, such as [MD5](https://github.com/blueimp/JavaScript-MD5) hashing liblary, [ZXCVBN](https://github.com/dropbox/zxcvbn) password strength estimator or [materialize](https://materializecss.com/) functions 