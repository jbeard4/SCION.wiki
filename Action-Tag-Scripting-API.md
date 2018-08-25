This document describes features of SCION that are not part of the SCXML specification. 

Concepts
========

SCION has built-in support for the tags described as [Executable Content](http://www.w3.org/TR/scxml/#executable) in the SCXML specification.

The functionality provided by these tags can also be accessed programmatically via JavaScript in a `<script>` tag, or in any SCXML JavaScript expression. This can be useful if, for example, you have already described your executable content in JavaScript, but wish to, for example, send an event using SCXML `<send>`. 

API
===

assign
------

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
----------------

Just use regular JavaScript `if`, `elseif`, `else` statements.

foreach
-------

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

raise
-----

`this.raise(eventName : String)`

cancel
------

`this.cancel(sendid : String)`

send
----

```javascript
this.send(event : Event [, options : SendOptions])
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
