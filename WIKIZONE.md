**_Wiki is under constructon!_**

![](https://i.imgur.com/gqYRsSs.jpg)

&nbsp;

# Welcome to the rora-js wiki!

&nbsp;

## ░░░ What is rora js?

Rora js is a set of shortcuts and javascript methods (wheels/gears = rora) wrapped in a single file that is called "library" (for us, a toolbox = haguruma) that make life easier for those who have to develop front-end side both on a site and an app.

This library was born with the intent to speed up the writing of the code. However, she is still a pure javascript daughter and, in fact, works with her objects leaving you free to return to the native version of the code whenever you can (or want).
Yes, objects! Rora doesn't have "this" because it works one or more specific objects (you'll see how it works later).

## ░░░ Rora is mvc?

Rora js is therefore a valid "alternative" (in every sense) to the classic you've always seen and used but it isn't a mvc engine. It is a rapid library to perform rapid changes on frontend side and dom in every situation.

## ░░░ Where are you?
for conclude this little intro you are into the "reference", or a page where you can find all the entries in the user manual of this framework.

## ░░░ What is the status of works?
At present rora-js is in beta. We are building the system, so it is certainly possible to encounter malfunctions, bugs and limitations. Wait ... everything has its own solution.


&nbsp;

&nbsp;

---
Status ::: Undere costruction | Experimental | Beta<br />
Testing ::: Web browser | Cordova app | Other under testing...<br />
Release ::: /*rora-js v[β]0.33*/

---

&nbsp;

# Api / User manual

░░░ **Installation**

Local file install:<br />
[⍌ ShapeGroup - rora js min pack](https://github.com/ShapeGroup/rora-js/raw/master/rora-packs/rora-js.min.zip)<br />
[⍌ ShapeGroup - rora js dev pack](https://github.com/ShapeGroup/rora-js/raw/master/rora-packs/rora-js.dev.zip)

Called via rawcdn:<br />
[⍫ rawcdn](https://github.com/ShapeGroup/rora-js/tree/master/rora-deploy)
`https://rawcdn.githack.com/ShapeGroup/rora-js/5396e8f5e6723640ee8803039860189184909d89/rora-deploy/rora.min.js`

NPM Package:<br />
[⍢ under costruction ](try later...)


&nbsp;

░░░ **Script starter...**

the framework must be placed at the top of the page. Mainly on the `<head>` tag. Once you read the Dom it will start in all its functions.
Once this is done, you can create your own scripts. follow the example:

```
<head>
  <script src="rora.min.js"></script>`
</head>
<body>
   ...
</body>
<script>
 my custom scripting
</script>

```

to start a custom script it will be necessary, of course, to understand at which point of the upload is its own interface.
We could directly use the events in pure js but rora offers different starters:

* onDomTreeReading   -> the code of page is under reading and updating
* onDomTreeReaded    -> the code of page is ready
* onContentIsLoaded  -> the content of page is loaded
* onWindowUnload     -> the page exit or start (_experimental - not recommended_)


```
</body>
<script>

  onContentIsLoaded(() => {
    my custom script
  });

</script>
```

A simple "Hello world!" Demo page with starters: [✱ Hello world!](https://jsfiddle.net/ShapeGroup/6rjyeuk1/) &nbsp;&nbsp;&nbsp;&nbsp;_{use ctrl/⌘+click}_

&nbsp;

░░░ **syntax and logic**

Rora js differs from other frameworks both for some technical and practical peculiarities. For example, Rora has more than one approach to creating a script.

Query Linear:

```
doc.find("anytarget").methods(do).methods(do).methods(do);
```

Query unLinear:

```
doc.find("anytarget")
.methods(()=>{ ... })
.methods(()=>{ ... })
.methods(()=>{ ... });
```

Waterfall style:

```
var myTarget = doc.find("anytarget");
doc.methods1(myTarget, do);
doc.methods2(myTarget, do);
```

Fusion style:

```
var myTarget = doc.find("anytarget");
doc.methods1(myTarget, do);
doc.methods2(myTarget, do).methods2(do).methods3(do);
```

You will have noticed that the processes all start from the "doc" abbr, It's the main of system and without you can not start anything.
In any case the same thing always happens:

_search for a target_ 🡺 _turn the target into an array of elements_ 🡺 _keep these elements in a javascript object_ 🡺 _pass the object to the methods_.

In the framework, each result is stored in a specific object and processed / recalled through its properties.

The main objects are:
<table width="100%">
<tr>
  <td>**doc**</td>
  <td>Abbr of window.document.</td>
<tr>
<tr>
  <td>**finder**</td>
  <td>keeps every target of find() method.</td>
<tr>
<tr>
  <td>**node** & **collection**</td>
  <td>keeps every finder array for a one or multiple dom node</td>
<tr>
<tr>
  <td>**response**</td>
  <td>the answer container for ajax calls</td>
<tr>
</table>

Of every object it is possible to have the properties in every moment.
One of the most comfortable things to remember is that, node and collection, return their own dom object:

```
var X = doc.find("#X");
doc.method(X,(node)=>{

   node.method();

   or in pure javascript

   node.html.jscoding....

});
```

With this last example, in addition to having seen how a function of a method is started, we have seen how it is possible to work on each object.

&nbsp;

***

&nbsp;

### ░░░ Rora js Methods

&nbsp;

🢖 find() // <b>find and storize target</b>

find is a main method to aggregate every target to work with.
Returns node (the list for a single html node) and collection (the list of multiple objects). The whole framework needs this method to work objects and methods.

some examples:

```
doc.find("#target)");
doc.find(".anytarget)");
doc.find("#target > .anytarget)");

doc.find(".anytarget:first-child)");
doc.find(".anytarget:last-child)");
doc.find(".anytarget:nth-child(N))");

var myTarget = doc.find("anyClassIdEtc)");

```

&nbsp;

🢖 mods() // <b>dom modificator</b><br />
<i>**ALERT: MODS IS UNDER COSTRUCTION AND WE ARE CHANGING IT**</i>

rora does not have a function for every get, set or modifier of Dom elements. We preferred a single call, as if we had a "modifier panel" and we could select the "mods" we needed.

Using the mods method is very simple:

```
doc.find(".mytarget").mods("new-css" , "color: blue");
```

So... Just call mods the modifier you want to get the value (or replace it, or create it) of the targeted element.<br/>
in this version of the framework there are:

> [✱](https://github.com/) "get-css" : get css values<br />
> [✱](https://github.com/) "set-css" : replace or create css values //under costruction<br />
> [✱](https://github.com/) "new-css" : create or rewrite a new style attribute<br />

> [✱](https://github.com/) "get-attribute" : get attribute of element<br />
> [✱](https://github.com/) "set-attribute" : set/rewrite attribute of element<br />
> [✱](https://github.com/) "del-attribute" : delete attribute of element<br />

> [✱](https://github.com/) "add-class" : add a class<br />
> [✱](https://github.com/) "del-class" : remove a class<br />
> [✱](https://github.com/) "replace-class" : replace a class<br />
> [✱](https://github.com/) "toggle-class" : toggle a class<br />

> [✱](https://github.com/) "wrap"  : wrap element into a container ( a pre-code ) //under costruction<br />
> [✱](https://github.com/) "unwrap"  : unwrap target container<br />

> [✱](https://github.com/) "write" : write/override code whit textContent<br />

> [✱](https://github.com/) "code-override" : write/override code<br />
> [✱](https://github.com/) "code-prepend" : write code after opening target<br />
> [✱](https://github.com/) "code-append" : write code before closing target<br />
> [✱](https://github.com/) "code-beforeElement" : write before element target<br />
> [✱](https://github.com/) "code-afterElemen" : write after element targett<br />

&nbsp;

🢖 loop() // <b>cycle the elements</b>

it is a main method that cycles objects and its contents. In a nutshell ... a _for cycle_.<br />
loop is expandable to sub-function.

```
var X = doc.find(".X");
doc.loop(X, (node,collection) =>{
   now you can work node and collection
});
```

[✱ open exemple](https://jsfiddle.net/ShapeGroup/qgk72pur/)

&nbsp;

🢖 on() // <b>events and action selector</b>

It's a simple method to select an activator event and its consequence. "on" is expandable to sub-function.<br />
The syntax is similar to the following:

```
var link = doc.find("a");
doc.on(link , "click" , (node,collection) =>{
    now you can work node and collection after the action
});
```

"on" has many variables... including:

> [✱](https://jsfiddle.net/ShapeGroup/dt4r5afv/) "click": simple click event<br/>
> [✱](https://jsfiddle.net/ShapeGroup/fy0naocs/) "doubleclick" : a double click event<br />
> [✱](https://jsfiddle.net/ShapeGroup/gmpfrhuo/) "middleclick": middle click event<br />
> [✱](https://jsfiddle.net/ShapeGroup/vxqwpsj4/) "auxclick" : context menu event<br />
> [✱](https://jsfiddle.net/ShapeGroup/e2ka9s4x/) "short-tap" : a timed for click event<br />
> [✱](https://jsfiddle.net/ShapeGroup/e2ka9s4x/) "long-tap" : a timed for click event<br />
> [✱](https://jsfiddle.net/ShapeGroup/o2ts34yj/) "mouse-enter" : on pointer enter in finder elements<br />
> [✱](https://jsfiddle.net/ShapeGroup/o2ts34yj/) "mouse-exit" : on pointer exit from finder elements<br />
> [✱](https://jsfiddle.net/ShapeGroup/o2ts34yj/) "mouse-move" : on pointer move into finder elements<br />
> _all return node, collection, clicker (the clicked element)_<br />

> [✱](https://jsfiddle.net/ShapeGroup/rvusmojn/) "scroll" : on scroll event<br />
> _return : node, collection, clicker, ViewportDistance.top&nbsp;left&nbsp;right&nbsp;bottom,&nbsp; ElementDistance.top&nbsp;left&nbsp;right&nbsp;bottom_<br />

> [✱](https://jsfiddle.net/ShapeGroup/okehduyL/) "swipe" : swipe action on target<br />
> _return : node, collection, clicker, swipedirection_<br />

> [✱](https://jsfiddle.net/ShapeGroup/qd1wjhpo/) "drag-on" : on drag for any direction <br />
> _return : node, collection, clicker, drag.axis.x&nbsp;y_<br 

> [✱](https://jsfiddle.net/ShapeGroup/Lh6vyaxq/) "drag-left right up bottom": dynamic drag of scene objects<br />
> _return : node, collection, clicker, drag.direction.left&nbsp;right&nbsp;top&nbsp;bottom_<br />

&nbsp;

░░░ actor() | **call actor function**

actor is a simple method for making a call. In practice it invokes an external function by its name to which you can pass the values you want. It have a very simple sintax:

```
doc.find(".test_X").actor(MyActorTest);
function MyActorTest(){
    alert("I'am function actor!");
};
```

[✱ open demo](https://jsfiddle.net/ShapeGroup/eqk61xz8/)

&nbsp;

░░░ include() | **include / injection via js**

include and inject are two techniques to bypass php and to templetize (also via action) html elements.

Although it is highly discouraged to use ajax techniques to include content on a website, it is also true that, on apps, it is the exact opposite.

Both include and inject have two types of syntax ... the normal one and the automated one (automa).

By custom script syntax:

```
var myIncludeTarget = doc.find("#incudehere");
doc.include(myIncludeTarget , "myincludefilename.html");
```

or via automa syntax:
```
<div data-include="myincludefilename.html"></div>
```

If _include_  work in auto on specific div before load contents, injection is full automation technique to include html file when a specific event is called (for exemple... a click on menu).

```
<a data-injector="click, #myTarget, myincludefilename.html">MENU VOICE</a>
```

[✱ javascript demo : include work only on local html file, this is a demo of usable code](https://jsfiddle.net/ShapeGroup/sc4kx58f/4/)

&nbsp;

░░░ talk() | **ajax, the talk method**

the "talk" method handles calls in ajax.
It is surely destined to evolve however, in this version, we have this simple syntax to manage it:

```
doc.talk(
    "type-post",    //or get
    "mode-server",  //or unlinear
    "output-text",  //or xml
    "url",          //the url for talk
    (response) =>{ 
        .....
    }
);
```

in the first parameters we manage the call ajax.
to be precise, we manage if:
- the method is post or get,
- if the mode is asynchronous or linear,
- if we require an xml or text answer
- with which page we are talking about

finally we have his response.

this answer can currently be managed in this way:

```
doc.talk(
    "type-post", 
    "mode-server",
    "output-text",
    "url",

    (response) =>{ 
        if (response.start) {
             //request is started!
             .... 
        }
        if (response.data) {
             //data answer writed
             doc.find("#idtest").mods("write", answer.data);
        }
        if (response.success) {
             //alert("request is ended!");
             ....
        }
    }
);
```

[✱ auto and "on click" demo](https://jsfiddle.net/ShapeGroup/kxeacLmv/)

for now this is everything.

&nbsp;

***
