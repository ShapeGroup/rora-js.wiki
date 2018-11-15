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

&nbsp;

&nbsp;

---

Testing ::: Web browser | Cordova app | Other under testing...

---

&nbsp;

# Api / User manual

░░░ **Installation**

call by rawcdn
`https://rawcdn.githack.com/ShapeGroup/rora-js/87a497f5ce49a95f2f0afc806e3fd4b23036062b/rora.min.js`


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

A simple "Hello world!" Demo page with starters: [LINK > Hello world!](https://jsfiddle.net/ShapeGroup/6rjyeuk1/) &nbsp;&nbsp;_{use ctrl/cmd+click}_

&nbsp;

░░░ **syntax and logic**

Rora js differs from other frameworks both for some technical and practical peculiarities. For example, Rora has more than one approach to creating a script.

Query Linear:

```
doc.find("anytarget").methods(do).methods(do).methods(do);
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
  <td>**answer**</td>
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

<table width="100%">
<tr>
<td>find()</td>
<td>
<b>find and storize target</b>

find is a main method to aggregate every target to work with.
Returns node (the list for a single html node) and collection (the list of multiple objects). The whole framework needs this method to work objects and methods.

```
doc.find("#X").do.do.do...

or...
var X = doc.find("#X");
```

</td>
<tr>
<tr>
<td>loop()</td>
<td>
<b>cycle the elements</b>

it is a main method that cycles objects and its contents. in a nutshell ... a cycle for.
loop is expandable to sub-function.

```
var X = doc.find(".X");
doc.loop(X, (node,collection) =>{ now you can work node and collection });
```

</td>
</tr>

<tr>
<td> on() </td>
<td>
<b>events and action selector</b>

It's a simple method to select an activator event and its consequence.

the syntax is similar to the following:

```
var X = doc.find(".X");
doc.on(X,"click", (node,collection) =>{
    now you can work node and collection
});
```

on() has many variables... including:

* [on click](https://jsfiddle.net/ShapeGroup/dt4r5afv/): simple click event;
* [on doubleclick](exempleundercostruction) : a double click event;
* [on middleclick](exempleundercostruction) : middle click event;
* [on rightclick](exempleundercostruction) : context menu event;

* [on short-tap](exempleundercostruction) : a timer for click event;
* [on long-tap](exempleundercostruction) : a timer for click event; 

* [on mouse-enter](exempleundercostruction) : on pointer enter in finder elements;
* [on mouse-exit](exempleundercostruction) : on pointer exit from finder elements;
* [on mouse-move](exempleundercostruction) : on pointer move into finder elements;

[on scroll](exempleundercostruction)
[on swipe](exempleundercostruction)
[on drag](exempleundercostruction)
[on drag-left](exempleundercostruction)
[on drag-right](exempleundercostruction)
[on drag-up](exempleundercostruction)
[on drag-down](exempleundercostruction)
[on stop-drag](exempleundercostruction)
</td>

</tr>
</table>



░░░ actor() | **call actor funciton**

░░░ include() | **include / injection via js**

░░░ mods() | **dom modificator**

░░░ talk() | **ajax, the talk method**