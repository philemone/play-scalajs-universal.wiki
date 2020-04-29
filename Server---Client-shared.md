## Server - Client shared project

Title tells it all.

This part of the project is used to define models (`case class`) used both in back-end as well as in front-end. It also contains trait defining API methods. This trait is later used to create definitions of those functions (on back-end side) and to create API client on front-end.

Shared project is made of one source folder but while compiling it creates two new folders `.js` and `.jvm`. Source code is translated to JVM requirements as well as to scala.js ones which allows us use once defined piece of code in two places. 

