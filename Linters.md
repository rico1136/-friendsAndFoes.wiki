# Linters
A linter is important to make sure you write your code to the standards set. They are there to help you and give warnings when they think you can write better. Most of the time you can configure your linter the way you like or choose one that fits your preferences. The linters i am going to look at are:
* [JSLint](https://www.jslint.com/)
* [JSHint](https://jshint.com/)
* [ESLint](https://eslint.org/)

## JSLint
The oldest linter for javascript and comes preconfigured. It is as simpel as installing it and start to use it.
### Pros
* Ready to go from the start

### Cons
* Older documentation
* Not configurable
* No support for ES6 


## JSHint
The successor of JSLint. It has learned from the mistakes of JSHint and tried to fix these in the new and improved JSHint
### Pros
* Community driven
* Better documentation
* Configurable
* Support for libaries

### Cons
* Cannot create custom rules
* Only basic ES6


## ESLint
The fully configurable linter. It is relatively new and you almost have to make the linter yourself. It gives the errors based on the rule so you know what is failing.
### Pros
* Most of the time integrated in your IDE
* Create own rules
* Has standard rules
* Completely supports ES6
* Nice documentation
* Easy to share configuration

### Cons
* Slower then the others
* Hard to get into because of all the things you can do


## Conclusion
With 7 million downloads weekly I will use ESLint as a linter for this project. It is best to get started with this linter as soon as possible because it has so much utility. For this project I will use some configurations from: [ESLint standard](https://github.com/standard/eslint-config-standard). Because I don't have the knowledge or the time to start writing my own rules. Also this has the full support of ES6 which i want to use for this project.

### Resources
* [Linters compare by a community](https://www.slant.co/topics/2411/~best-javascript-linting-tools)
* [Comparing 3 linters](https://codeburst.io/javascript-linting-tools-comparison-ebcb4aa23c49)