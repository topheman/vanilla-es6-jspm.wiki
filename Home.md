**[For instructions or shorter introduction, follow this link ...](https://github.com/topheman/vanilla-es6-jspm#vanilla-es6-jspm)**

[Link to public trello board](https://trello.com/c/tCihMVXM/46-introduction)

For the last two years, we've been hearing a lot about **ES6**. For the last few months, more and more people have started to embrace it, with the help of tools like [Babel](https://babeljs.io/).

Now, it's just here and we should use it.

New tools come to help us at this task. One of them is [jspm](http://jspm.io/) (a package manager for the SystemJS universal loader).

* No more bower
  * You can install modules from npm, github, bower (almost anywhere in fact)
* No more browserify or webpack
  * You can use any type of module (ES6, AMD, CommonJS ...)
  * Multiple transpilers available (ES6, TypeScript, CoffeeScript ...)
  * You still have plugins that will let you require css, html or whatever ...

It's recommended in [aurelia.io](http://aurelia.io/).

*Note* : There are a lot of yeoman generators using bower or others with production-ready workflows, for most of the frameworks but I couldn't find some for angular 1.x with ES6 and jspm.

**TL;DR** : I'm gonna make my own **angular/ES6/jspm stack**, starting with **vanillaJS**

##Long term Roadmap

###First step

The first step is to have a fully functionnal workflow for a **JavaScript based, framework agnostic and production ready app, using ES6+ and jspm**, with the following features :

* Development server with livereload
* Sass
* ES6+ debugging (sourcemaps)
* Production build
* Unit Tests
* e2e Tests
* jshint
* ...

This is what this project [topheman/vanilla-es6-jspm](https://github.com/topheman/vanilla-es6-jspm) is about.

Follow the [public trello board](https://trello.com/c/tCihMVXM/46-introduction) for a more precise roadmap.

###Endgoal

The endgoal is to have the same as above, Angular 1.x oriented : an **Angular/es6/jspm project boilerplate**, with the features listed above, customized for Angular, with some code base written in Angular, ES6 style with maybe the following features :

* ngInject
* use ES7 decorators ? (not so sure about that) [¹](#footnotes)

This will be a separate project, based on this one.

-----------

###Footnotes

1. There are decorators in Angular 2, but since they changed a lot of concepts, it might be misleading for a team-members (more over, I've seen multiple people implementing them, not one uses them the same way). I may change of advice in time ...