## The differences ##

There are various types of dialog windows, generally they are divided into Modal dialogs and Modeless dialogs.

The difference between those is that the modal dialog requires an input from the user, it cannot be hidden and it doesn't allow to focus the opener window till the dialog is closed.

The modeless dialog instead allows to focus the opener window cause it doesn't require the response from the user, so it can be hidden too.


## The problem ##

What are the behaviors of the modal dialogs and modeless dialogs in JavaScript? The modal dialogs block the execution of the script till the user gives the input, and the modeless dialogs don't exist in the pure JavaScript.

So, if you need to show a modal dialog to the user and in the meantime do some other code in JavaScript you can't by using the default dialogs offered by JavaScript (alert(), prompt() and confirm()), because they block the execution of any code.


## The solution ##

Using JQuery in you project will make it easier to find a nice plugin which does this task (also better than this library). However, if you're not planning to use JQuery, it seems meaningless to import that huge framework to only integrate a plugin: at this point this library is the perfect solution if you only need the customizable dialogs and nothing else.

So I solved the problem making a function named `dialog()` which provides an asynchronous modal dialog: *modal*, because the user cannot hide it or focus the opener document (using CSS), *asynchronous*, because it allows the execution of code not related with the dialog.


## Documentation ##

You can read the short documentation at the beginning of the `dialog.js` file.
A more exhaustive documentation is provided in the `Documentation` section.


## Live demo ##

You can see the three live examples [here][demo].


## Compatibility ##

The codes (script and style) are compatible with all major browsers. They were tested with IE8, Chrome, Opera, Firefox and Safari Mobile, with success. The stylesheet is also W3C valid.

Anyway the software is provided with NO WARRANTY and AS IS. If you find bugs you might report them on the [github project issues][issues].


## Changelog ##

You can also see the changelog of the various releases with the date of when they have been released.

Please refer to the [changelog.md][changes] file.


## License and sharing ##

Made by: Matteo Bernardini, [@mttbernardini][author].

This project is shared with the MIT license.  
Please refer to the LICENSE file for further information.


[issues]:  https://github.com/mttbernardini/dialog/issues
[changes]: https://github.com/mttbernardini/dialog/blob/master/changelog.md
[demo]:    https://mttbernardini.github.io/dialog/demo.html
[author]:  https://twitter.com/mttbernardini
