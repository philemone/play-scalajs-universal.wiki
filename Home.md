## Welcome traveler!

You came across a wiki of **universal framework of web application written in Scala language**! _(short and catchy, isn't it?)_

The aim of this project was to build a universal framework of web application in Scala. 

This framework should simplify building advanced projects, cut production costs, decrease development time of new applications and increase code security by using Scala language attributes and Scala.js tools. 

Created framework division is an important part of this project. So we've got five subprojects: 

* two client applications,
* server,
* [clients co-shared module](https://github.com/Filemon279/play-scalajs-universal/wiki/Clients-shared-project),
* [client/server co-shared module](https://github.com/Filemon279/play-scalajs-universal/wiki/Server---Client-shared). 

One of the main goals was to provide functionalities for application with possibility to disable it without other parts infraction. 

Furthermore created framework is using different technologies, as so client applications are based on **Single Page Application** (SPA) style created with **[React](https://github.com/japgolly/scalajs-react)** components. 

Server contains authorization services based on session identification sent along with user requests. 

Procest is set inside Docker containers. 

Non-relational database **[MongoDB](https://www.mongodb.com/)** and this framework are placed in separate containers. Server-client communication is based on **API RPC**, which was implemented using **[Autowire](https://github.com/lihaoyi/autowire)** library.

