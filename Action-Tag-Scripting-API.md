This document describes features of SCION that are not part of the SCXML specification. 

**Note that this document refers to APIs which are valid for SCION v0.0.10, but which may change in a future release.**

Concepts
--------

SCION has built-in support for the tags described as [Executable Content](http://www.w3.org/TR/scxml/#executable) in the SCXML specification.

The functionality provided by these tags can also be accessed programmatically via JavaScript in a `<script>` tag, or in any SCXML JavaScript expression. This can be useful if, for example, you have already described your executable content in JavaScript, but wish to, for example, send an event using SCXML `<send>`. 

API
---

Note that all of the following code samples should be correct, but have not been explicitly tested.

assign
======

You can assign to elements in the SCXML datamodel directly using JavaScript assignment expressions. This works pretty much as you would expect, for example:

```xml
<scxml>
	<datamodel>
		<data id="foo" expr="1"/>
	</datamodel>

	<state id="a">
		<onentry>
			console.log(foo);	//prints 1
			foo = 2;
			console.log(foo);	//prints 2
		</onentry>
	</state>
		
</scxml>
```

if, elseif, else
================

Just use regular JavaScript `if`, `elseif`, `else` statements.

foreach
=======

Just use regular JavaScript functional array methods, e.g.

```xml
<scxml>
	<datamodel>
		<data id="foo" expr="[1,2,3]"/>
	</datamodel>

	<state id="a">
		<onentry>
			//prints 1\n2\n3\n
			foo.forEach(function(n){
				console.log(n);	
			});	
		</onentry>
	</state>
		
</scxml>
```

log
===

`$log(s : String)`

By default this will delegate to `console.log`. If your environment supports `console.log`, you can simply invoke this directly.

raise
=====

`$raise(eventName : String)`

Note that `$raise` is not exposed in top-level `<script>` tags, which is to say, the `$raise` function in not a local variable in `<script>` tags which are children of the root `<scxml>` element. Instead, `$raise` is available in entry, exit, and transition actions.

cancel
======

`$cancel(sendid : Number)`

send
====

```javascript
$send(event : Event [, options : SendOptions])
```

Event is an object of the form: 
```
{
	"target" : String
	"name" :  String
	"type" :  String
	"data" : String
	"origin" : String
}
```

SendOptions is an optional object of the form:
```
{ 
	"delay" : Number
	"sendId" :  String
}
```

Note that because SCION's default `<send>` implementation is somewhat limited, SCION provides two methods of overriding or extending the built-in `send` functionality.  

The first method is to pass in a `send` function as a property of the `options` object, on `scion.SCXML`. E.g.

```javascript
var scxml = new scion.SCXML(model,{send : function(event,sendOptions){
	//fill in send implementation here
}});
```

This function will then take the place of the `$send` function.

The second method is to override the code generated for the `<send>` tag. You can learn more about SCION's approach to custom tags and code generation [here](https://github.com/jbeard4/SCION/wiki/Custom-Action-Tags).

The built-in code generation function for send is the following:

```javascript
function(action){
            return "$send({\n" + 
                "target: " + (pm.platform.dom.hasAttribute(action,"targetexpr") ? pm.platform.dom.getAttribute(action,"targetexpr") : JSON.stringify(pm.platform.dom.getAttribute(action,"target"))) + ",\n" +
                "name: " + (pm.platform.dom.hasAttribute(action,"eventexpr") ? pm.platform.dom.getAttribute(action,"eventexpr") : JSON.stringify(pm.platform.dom.getAttribute(action,"event"))) + ",\n" + 
                "type: " + (pm.platform.dom.hasAttribute(action,"typeexpr") ? pm.platform.dom.getAttribute(action,"typeexpr") : JSON.stringify(pm.platform.dom.getAttribute(action,"type"))) + ",\n" +
                "data: " + constructSendEventData(action) + ",\n" +
                "origin: $origin\n" +
            "}, {\n" + 
                "delay: " + (pm.platform.dom.hasAttribute(action,"delayexpr") ? pm.platform.dom.getAttribute(action,"delayexpr") : getDelayInMs(pm.platform.dom.getAttribute(action,"delay"))) + ",\n" + 
                "sendId: " + (pm.platform.dom.hasAttribute(action,"idlocation") ? pm.platform.dom.getAttribute(action,"idlocation") : JSON.stringify(pm.platform.dom.getAttribute(action,"id"))) + "\n" + 
            "});";
}
```

You can override this as follows.

```javascript
scion.ext.actionCodeGeneratorModule.gen.actionTags[""].send = function(action){
	//return javascript string
};
```

