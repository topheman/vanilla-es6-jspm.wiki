#Presentation

[For instructions or shorter introduction, follow this link ...](https://github.com/topheman/angular-es6-jspm#angular-es6-jspm)

##Introduction

For the last two years, we've been hearing a lot about **ES6**. For the last few months, more and more people have started to embrace it, with the help of tools like [Babel](https://babeljs.io/).

Now, it's just here and we should use it.

New tools come to help us at this task. One of them is [jspm](http://jspm.io/) (a package manager for the SystemJS universal loader).

* No more bower, no more browserify or webpack
* You can use any type of module (ES6, AMD, CommonJS ...)
* You can install those modules from npm, github, bower (almost anywhere in fact)
* You still have plugins that will let you require css, html or whatever ...

It's used by default in [aurelia.io](http://aurelia.io/).

*Note* : There are a lot of yeoman generators using bower or others with production-ready workflows, for most of the frameworks but I couldn't find some for angular 1.x with ES6 and jspm.

**TL;DR** : I'm gonna make my own angular/ES6/jspm stack.

##Endgoal

The endgoal is to have a fully functionnal workflow for angular 1.x, using ES6+ and jspm, with the following features :

* Development server with livereload
* Sass
* ES6+ debugging (sourcemaps)
* Production build
* Unit Tests
* jshint
* Angular written ES6 style
	* ngInject
	* use ES7 decorators ? (not so sure about that) [¹](#footnotes)
* ...

##Roadmap

I will make a first version **without any angular code**, only a simple project with enough code base in ES6 to get to challenge jspm, this will be the versions tagged **v0.x**.

Once this done, I'll get to the next level : add angular. This will be the versions **v1.x**

See the [Releases section](https://github.com/topheman/angular-es6-jspm/releases) for more informations.

-----------

###Footnotes

1. There are decorators in Angular 2, but since they changed a lot of concepts, it might be misleading for a team-members (more over, I've seen multiple people implementing them, not one uses them the same way). I may change of advice in time ...