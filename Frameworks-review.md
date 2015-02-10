- Assignment: [Google Docs](https://docs.google.com/a/ku.th/document/d/1xlXVHID-iYFiBKE4NBcXaZBr-qxSd6Byfk4dyj6_gcc/edit) (requires KU email)

## The competitors

We have chosen the following frameworks for comparison:

- Spark Framework
- Play Framework
- Google Web Toolkit (GWT)

Spark seems to be very minimal and should be easy to learn. However, its suitability for larger project should be explored.

Play, on the other hands seems to be comparable to modern web frameworks in other languages with [WebSockets](https://www.playframework.com/documentation/2.3.x/JavaWebSockets), [form](https://www.playframework.com/documentation/2.3.x/JavaForms) and [template engine](https://www.playframework.com/documentation/2.3.x/JavaTemplates) it should be perfectly suitable for the job but its learning curve should be judged.

GWT advertises itself as a web application builder and use a novel way of handling user interaction similar to ASP.net. This should be useful when the developer doesn't have much JavaScript experience but our main task is to create a RESTful API for the mobile application to consume, its suitability is left to be decided.

The scoring is:

* Ease of learning - How easy it could be learned
* Coupling - Does the components works well with each other? A good way to look at this is how the template interact with the rest of the framework
* Bells and whistles - Do they have any prebuilt component that could be useful, for example [a built in CRUD admin](https://docs.djangoproject.com/en/1.7/ref/contrib/admin/)?
* Suitability - Is it suitable for the job? Frameworks that does not contain all components (such as database connector) must be reviewed together with external libraries that does that job
* Project health - When is the last release and commit?
* Security - Do they have security features (escaping HTML, XSRF protection, etc.)? How they handle security cases. Do they have a security bounty? Responsible disclosure policy? How many CVE are discovered last year and how they're handled?
* Documentation - when working with that framework, does the documentation and StackOverflow has the answers you needed to finish your work?
* Modules - Do they have a module repository or a list of it? What are the modules that could reduce our work?
* Concise - More code is more bugs. Our code should be concise yet clear and let the framework do the hard work.

To review, we will create a calculator that does addition of two numbers given on a form. This isn't perfect, as the database and REST system is not tested but it should fits in the duration of this study

## Spark Framework

*This section is written by @winvaris*

* [Homepage](http://sparkjava.com/)
* [Calculator](https://github.com/winvaris/chokepedCalculator)

Spark is one of the simplest framework to learn to use. It gives us just enough function of which we can use it to create a calculator from it. Though it may be quite difficult for me, but I think for most of the people who have experienced some of the other frameworks before should be able to learn how to use this framework easily.

It does not really follow the model-view-controller pattern used in other framework since Spark intended to allow the user to create quick web-application in Java with minimal effort.

Ease | Coupling | B&W | Suitability | Health 
-----|----------|-----|-------------|--------
  8  |     5    |  3  |      9      |    5

Security | Docs | Modules | Concise | Overall
---------|------|---------|---------|---------
    ?    |  9   |    5    |    9    |    7

## Play Framework

*This section is written by @tandooky*

* [Homepage](https://www.playframework.com/)

Play Framework is very suitable for learning new framework. It provides tutorial which can explain clearly what it can help creating application. About installing, it seems to be hard if we don't have Homebrew to download Play Framework and activator for starting. To create a new project, a command line is used. It will create basic template for application which is controlled by HTML but you have to set the route of every method that has been called. It also provides a database driver. Many function of Play Framework are documented in its homepage.

I suggested this framework as a framework to help in our project because it provides functions which support the application and easy for. 

Ease | Coupling | B&W | Suitability | Health 
-----|----------|-----|-------------|--------
  9  |     8    |  7  |      8      |   10

Security | Docs | Modules | Concise | Overall
---------|------|---------|---------|---------
9/10     | 8/10 |  7/10   |  7/10   | 8/10

## Google Web Toolkit

*This section is written by @awkwin*

* [Homepage](http://www.gwtproject.org)
* [Calculator](https://whskucalc.appspot.com) [Source](https://github.com/whsatku/gwtcalculator)

GWT seems not to be a full stack web framework. Its main task is to aid development of client side application and it doesn't do much on the server side. The documentation even recommends that Javabean is used on the server side.

The documentation for GWT seems to be lacking. Its website doesn't contain every information I need. I need to dive into the Javadocs which is hard to navigate but seems to be well written. StackOverflow has everything else I need.

On the plus side client side development is extremely easy. I don't need to write a single line of HTML (the Eclipse plugin can generate boilerplate page automatically) and the application is fully resides on the client side resulting in responsive application.

For the purpose of creating this review, I have chosen [Jersey](https://jersey.java.net) to be the server side component with [RestyGWT](https://resty-gwt.github.io/) to connect GWT with Jersey. It seems that configuring Jersey to work is quite hard and StackOverflow doesn't have answers to my question (some answer are same as in the docs, some outdated) and it took me over 4 hours to find a *single* XML tag that solved my problem and it is not present in the example code. RestyGWT on the other hands seems simple to use with some rough edges.

Installing my apps on App Engine is really simple. One click "deploy to app engine" and it works. I only need to fix the project Java compatibility to Java 7.

Ease | Coupling | B&W | Suitability | Health 
-----|----------|-----|-------------|--------
7/10 | 0/10     | 5/10| 4/10        | 10/10

Security | Docs | Modules | Concise | Overall
---------|------|---------|---------|---------
10/10    | 4/10 | 8/10    | 7/10    | 5/10

**Verdict:** Could be good for writing backoffice, but the API should be done with other framework.

## Summary

Name | Ease | Coupling | B&W | Suitability | Health 
-----|------|----------|-----|-------------|--------
Spark|   8  |     5    |  3  |      9      |    5
Play |      |          |     |             | 
GWT  |   7  |     0    |  5  |      4      |   10

Name | Security | Docs | Modules | Concise | Overall
-----|----------|------|---------|---------|---------
Spark|     ?    |  9   |    5    |    9    |    7
Play |          |      |         |         | 
GWT  |    10    |  4   |    8    |    7    |    5