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



░░░ **Methods**

░░░ find() | **find and storize target**

░░░ loop() | **loop storized target**

░░░ on() | **events and action selector**

[on click action](https://jsfiddle.net/ShapeGroup/dt4r5afv/)

░░░ actor() | **call actor funciton**

░░░ include() | **include / injection via js**

░░░ mods() | **dom modificator**

░░░ talk() | **ajax, the talk method**