# Javascript

1. A mousemove event [depends on the mouse to send the signal](https://stackoverflow.com/questions/5329661/is-there-any-way-to-accelerate-the-mousemove-event). What this means is that using the mousemove event for painting/erasing is insufficient.

    * Fix is to interpolate lines between each pair of mousemove event triggers

2. Javascript objects and arrays will shallow copy

    * "Fix" was to use JSON.parse(JSON.stringify()), but this was not always effective, and is not really a proper way to do deep copy
    * Eventual fix was to use an external library (lodash.js)

# Git

1. git rebase workflow will make it difficult to go back in time to track version changes

    * solution 1: implement versioning from the start (to keep track of these changes)
    * solution 2: use another workflow type
    * solution 3: use github issues to track features and bugs simultaneously, and use those to keep track of changes