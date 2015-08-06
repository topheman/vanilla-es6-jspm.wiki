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

You might find your answers under the [jspm section of the Reminder page](https://github.com/topheman/vanilla-es6-jspm/wiki/Reminder#jspm)

##Miscellaneous

###Project name

In versions before [v0.5.0](https://github.com/topheman/vanilla-es6-jspm/releases/tag/v0.5.0), the project was named `angular-es6-jspm`, I decided to rename it to `vanilla-es6-jspm` and split my project to make an angular/es6/jspm boilerplate in two projects : the one in vanillaJS, the one for angular, so that it could be easier to share/contribute/evolve each versions for me as well as for potentials contributors.