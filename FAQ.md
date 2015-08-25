#FAQ

##Setup

###Travis CI setup

Your build is failing on Travis CI ? If you have the following error :

```
GitHub rate limit reached. To increase the limit use GitHub authentication.
     Run jspm endpoint config github to set this up.
```

I made a step by step gist to help you resolve this : [Travis setup of Github token for jspm](https://gist.github.com/topheman/25241e48a1b4f91ec6d4)

##jspm

###What is jspm ?

[jspm](http://jspm.io/) is many things :

* [The SystemJS module loader](https://github.com/systemjs/systemjs) (built on top of [ES6 Module Loader Polyfill](https://github.com/ModuleLoader/es6-module-loader) - which implements dynamic module loading, following the ES6 spec)
* [The SystemJS Build Tool ](https://github.com/systemjs/builder)
* [The jspm CLI](https://github.com/jspm/jspm-cli) The package manager which couples the whole together
* Many other things such as the registry, the plugins ...

All you'll need to do is install the cli : `npm install -g jspm`

You'll learn to install depencencies like this : `jspm install jquery`

For more infos, see [the jspm getting started](https://github.com/jspm/jspm-cli/wiki/Getting-Started).

If you have other jspm related question, you might find your answers under the [jspm section of the Reminder page](https://github.com/topheman/vanilla-es6-jspm/wiki/Reminder#jspm)

##karma

###Why can't I see my console.logs on the terminal output ?

`console.*()` statements are polluting the report in the terminal, so I removed them from karma when you launch it with `npm test`.

You can have them launching `npm run test-unit`

This is done by modifying karma's configuration on the fly, the `client.captureConsole` attribute - see [#8171d9f](https://github.com/topheman/vanilla-es6-jspm/commit/8171d9f872a733c4d8e24e634bd57807d2c2e999) for implementation.

##protractor

###Why choose protractor for e2e testing since it's angular specific ?

As I explain in the [long term roadmap](https://github.com/topheman/vanilla-es6-jspm/wiki#long-term-roadmap), my endgoal is to make an angular/es6/jspm stack, so I decided to use protractor since it works very well with angular for e2e testing.

This is the only "angular-specific" tool you'll find in that project.

But since protractor is basically a wrapper around [WebDriverJs](https://github.com/SeleniumHQ/selenium/wiki/WebDriverJs), you can also use it **to test non-angular sites**, simply by disabling the `browser.ignoreSynchronization` flag in the config.

So, I added [utilities](https://github.com/topheman/vanilla-es6-jspm/blob/master/test/e2e/utils.js) to e2e test both angular and non-angular websites.

##Miscellaneous

###Project name

In versions before [v0.5.0](https://github.com/topheman/vanilla-es6-jspm/releases/tag/v0.5.0), the project was named `angular-es6-jspm`, I decided to rename it to `vanilla-es6-jspm` and split my project to make an angular/es6/jspm boilerplate in two projects : the one in vanillaJS, the one for angular, so that it could be easier to share/contribute/evolve each versions for me as well as for potentials contributors.