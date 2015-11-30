# Welcome to the ng-log4sure wiki!

## How does it work?

ng-log4sure is the angular module for  using log4sure in your angular application. This angular module makes it easier to use log4sure in angular framework and provides various short hands to log various things of your application in log4sure.com

## Pre-req

To use this angular module, you must load the log4sure.min.js. It can be found here https://log4sure.com/ScriptsExt/log4sure-0.1.min.js

## initializing ng-log4sure

### * Go to log4sure, create a free account and add a library (free) ==> grab a token for your library.

You should call the **$l4s.init** function at the start of your angular app in app.run code block with the token you get after creating a library with the token you got from step 1

### * functions

This angular module supports basic functions like **logText()**, **logError()**, **log()** for text, error and custom log respectively. They are wrappers for the similar methods in log4sure.js


### * directive

**l4s-track** is a very useful short hand that can be used as an attribute with any element. It takes a javascript event name. It will fire an text/event log in log4sure when the specified event will trigger. It will look for an id first, then for name to log it in log4sure server.

## Demo
For demo, codepen link: http://codepen.io/bsurela/pen/KdOmvO

* This codepen demo loads log4sure.min.js, loads the ng-log4sure module and uses it in a sample angular view and controller. It demonstrates how to initialize the angular app and how to use **l4s-track** directive and other functions provided by the module *



