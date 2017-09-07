This project is a light JS library providing basic modal dialogs for webpages, aiming to replace the built-in `alert()`, `prompt()` and `confirm()` which instead block JavaScript execution (hence the name "asynchronous").

The library provides one function `dialog()` in the global namespace (`window`), taking as argument an object of properties.

```js
prop = {
	type: "alert",
	title: "Message",
	content: "Hello, world!",
	callback: myFunc // Will be called when the dialog is closed
};

dialog(prop); // Shows the dialog box
```


## How to include ##

The inclusion on a project is really simple and only consist of adding the script and the default stylesheet:

```html
<link rel="stylesheet" type="text/css" href="/path/to/dialog_default.css">
<script type="text/javascript" src="/path/to/dialog.js"></script>
```


## Resources ##

- [Rationale][rat]
- [v2.x Documentation][doc2]


## License and sharing ##

Made by: Matteo Bernardini, [@mttbernardini][author].  
This project is licensed under the MIT license.


[rat]:  https://github.com/mttbernardini/dialog/wiki/Rationale
[doc2]: https://github.com/mttbernardini/dialog/wiki/v2.x-Documentation
[author]:  https://github.com/mttbernardini
