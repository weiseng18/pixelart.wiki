# Javascript

1. A mousemove event [depends on the mouse to send the signal](https://stackoverflow.com/questions/5329661/is-there-any-way-to-accelerate-the-mousemove-event). What this means is that using the mousemove event for painting/erasing is insufficient.

    * Fix is to interpolate lines between each pair of mousemove event triggers

2. Javascript objects and arrays will shallow copy

    * "Fix" was to use JSON.parse(JSON.stringify()), but this was not always effective, and is not really a proper way to do deep copy
    * Eventual fix was to use an external library (lodash.js)

3. Need to be very careful with regards to the scope of `this`

    * `this` could possibly refer to the `Window` object or the actual object in javascript
    * using `.bind()` will be useful
    * separately binded functions will access two different instances of the same object (?)

# Git

1. git rebase workflow will make it difficult to go back in time to track version changes

    * solution 1: implement versioning from the start (to keep track of these changes)
    * solution 2: use another workflow type
    * solution 3: use github issues to track features and bugs simultaneously, and use those to keep track of changes

2. git merge workflow might be equivalent to git rebase for single developer projects anyway

    * can just git rebase
    * can also force a new commit to be created, if you want each commit on master to track whole features/bug-fixes instead of single changes