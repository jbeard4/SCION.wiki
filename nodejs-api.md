# SCION node.js API reference

This document is meant to be a reference. For detailed examples of how to use SCION with node.js, see the following resources:

* [https://github.com/jbeard4/SCION#useinnode.js](https://github.com/jbeard4/SCION#useinnode.js)
* [https://github.com/jbeard4/SCION/tree/master/src/demo/nodejs](https://github.com/jbeard4/SCION/tree/master/src/demo/nodejs)
* [https://github.com/jbeard4/SCION/tree/master/src/demo/node-repl](https://github.com/jbeard4/SCION/tree/master/src/demo/node-repl)
* [https://github.com/jbeard4/SCION/tree/master/src/demo/node-web-repl](https://github.com/jbeard4/SCION/tree/master/src/demo/node-web-repl)

## package scion

* class NodeInterpreter
* class Event
* function annotateScxmlJson
* function json2model

## class NodeInterpreter

### constructor(model, options)

#### parameter model

This is a JavaScript object which gets initialized from an SCXML document. The conversion process is described as follows:

1. Convert SCXML to JsonML.
2. Annotate JsonML document so that it is more suitable for interpretration.
3. Resolve cross-references in annotated JsonML so that they are JavaScript object references.

To summarize:

SCXML &rarr; scxml-json &rarr; annotated-scxml-json &rarr; model

#### parameter options

The options object has the following optional properties:

##### send? : function (event,options)

The optional send callback is used to allow the environment to provide platform-specific implementations of send, which facilitates external communication and implementation of the SCXML &lt;send&gt; element. If the send callback is not specified, SCION will use its own default, internal implementation of &lt;send&gt;, which supports sending events to itself with delays, but does not support communication with other statechart instances.

The send callback has the following parameters:

* event : 
	* name : String
	* data : anything
	* origin? : String
	* target? : String

* options?
	* sendid? : String
	* delay? : Number, milliseconds

##### cancel? : function(sendid : String)

The optional send callback is used to allow the environment to provide platform-specific implementations of SCXML's &lt;cancel&gt; element. It accepts a sendid as a parameter. See the SCXML specification for more details on &lt;cancel&gt;.

##### origin? : String

The environment may set the original property in order to allow the SCXML instance to identify itself when using &lt;send&gt;. If the origin is set, the SCXML instance will attach it to the event passed to send().

### method start() : Configuration

This causes the SCXML intepreter instance to perform its initial step. It must be called before gen can be used.

### method gen(event) : Configuration

This causes the SCXML interpreter instance to process an event, which is passed in as an argument.

The **event** parameter is of the form:

* name : String 
* data? : anything
* origin? : String

## class Event

Event provides a simple constructor for creating events that may be passed into gen. Its use is ***optional***. Any JavaScript object that has a "name" property will be properly handled as an event by gen.

### constructor(name : String, data? : anything) 

Returns an Event object of the form:

* name : String 
* data? : anything

## function annotateScxmlJson(scxmlJson)

This is used in the toolchain to convert SCXML to a JavaScript object that can be passed to the NodeInterpreter constructor.

## function json2model 

This is used in the toolchain to convert SCXML to a JavaScript object that can be passed to the NodeInterpreter constructor.
