## How to include ##

First of all you have to include the script and the style (which you can customize) of the library in the `<head>` section of your page:

```html
<link rel="stylesheet" type="text/css" href="/path/to/dialog_default.css">
<script type="text/javascript" src="/path/to/dialog.js"></script>
```


### The `dialogSettings` object ###

The JavaScript code integrates 3 objects, the first it's a global object which includes the default values and behaviors of the function that shows the dialog: `dialogSettings`, which has the following properties (all strings):

- `defType`			default to *"alert"*, specify the default type of the dialog. Its possible values are *"alert"*, *"prompt"* and *"confirm"*.
- `defTitle` 		default to *"Message"*, specify the default title of the dialog.
- `defContent`		default to *"Missing text"*, specify the default message of the dialog.
- `okText`			default to *"OK"*, specify the text of the ok button.
- `continueText`	default to *"Continue"*, specify the text of the continue button.
- `cancelText`		default to *"Cancel"*, specify the text of the cancel button.


Changing this properties may be useful to localize the dialog box. For example, adding this code to the personal html page will show a confirm dialog with content in Italian, if the function `dialog()` is called without parameters:

```javascript
	dialogSettings = {
		defType: "confirm",
		defTitle: "Conferma",
		defContent: "Contenuto non impostato",
		okText: "Accetta",
		continueText: "Continua",
		cancelText: "Annulla"
	};

	// Show the default dialog
	dialog();
```

### The `dialog()` function ###

The second object is the main function that will show the dialog box: `dialog()`.

To specify the content, the type, the tile, etc... of the dialog you have to pass an object as first parameter to the function which has the following properties:

- *string*		`type`			specify the type of the dialog. Its possible values are *"alert"*, *"prompt"* or *"confirm"*.
- *string*		`title`			specify the title of the dialog. HTML is *not* supported.
- *string*		`content`		specify the message of the dialog. HTML is *not* supported.
- *string*		`placeholder`	if you selected a *prompt* dialog, this will be a placeholder text for the input box.
- *string*		`id`			specify an identifier that it will be returned with the `returnObj` object.
- *Function*	`callback`		specify the function to be executed when the dialog is closed. Its first argument will be the `returnObj`.
- *Object*		`vars`			is an object which works like a memory, where you can set the value of some variables that will be returned in the homonym object of the `returnObj` object.


This is an example of an AMD:

```javascript
	var parameters = {
		type: "prompt",
		title: "Example",
		content: "What's your name?",
	}

	// Show the dialog
	dialog(parameters);
```


### The `returnObj` object and the `callback` parameter of the `dialog()` function ###

The last object is the most important one which allows to know, when the user has closed the dialog box, if he has chosen ok, continue or cancel, what text he has typed in the input box, etc...

In fact, cause this kind of dialog boxes are asynchronous they allow the execution of the rest of the code (since when calling the function `dialog()` it doesn't return anything), so to know when the user has closed the dialog box a listener is added to the buttons *ok*, *continue* and *cancel*, which, when fired, executes the function passed with the `callback` parameter. The first argument of the callback function will be the `returnObj`, which contains the following parameters:

- *boolean*		`action`		true if the user has pressed ok or continue, false for cancel.
- *string*		`value`			is the value of the input box that is shown with the prompt dialog box. If the dialog box requested is not a prompt dialog it's set to *undefined*.
- *string*		`id`			is the same identifier passed when calling the `dialog()` function.
- *Object*		`vars`			is the same object passed when calling the `dialog()` function. Its utility could be, for example, to pass some variables between some subsequent dialogs.


This is the previous example, but with some callback functions:

```javascript
	var parameters = {
		type: "prompt",
		title: "Example",
		content: "What's your name?",
		callback: check,
		id: "first",
		vars: {foo: "bar"}
	}

	function check(obj) {
		if (obj.id=="first" && obj.action)
		dialog({
			type: "confirm",
			content: "Do you want your name printed on a message?",
			vars: {foo: obj.vars.foo, name: obj.value!=""?obj.value:"Unnamed"},
			callback: check,
			id: "second"
		});
		else if (obj.id=="second" && obj.action)
		dialog({
			//NB: default type is alert, so we don't need to specify it
			title: "Print out",
			content: "Hello "+obj.vars.name+"\nFoo: "+obj.vars.foo
		});
	}

	// Start the chain
	dialog(parameters);
```


## Live demo ##

You can see the three live examples reported on this guide [here](http://mttbernardini.github.io/dialog/demo.html).
