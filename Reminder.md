#Reminder

This part is only to keep track of some infos that may not be relevant anymore since jspm evolves fast, but might help me or other people in the long run.

##jspm

###About jspm

A major update has been done for the v0.17.0, so to be working with the versions to be, I've upgraded jspm :

* upgrade jspm to the current latest 0.18.2 - major upgrade was [v0.17.0](https://github.com/systemjs/systemjs/releases/tag/0.17.0)
* upgrade [jspm-cli to the latest beta](https://github.com/jspm/jspm-cli/releases/tag/0.16.0-beta) (so that it would be in sync) :
	* `npm install -g jspm@beta`
	* `jspm init`
	* `jspm install`
	* note : I restarted with a blank config (it became much thiner)

Once the [v0.16.0 was released](http://guybedford.com/jspm-0.16), I upgraded the project to this version - see [#fab819e](https://github.com/topheman/vanilla-es6-jspm/commit/fab819e7c702af4eb440cacf6c3f09f48498e806)

###jspm bundle-sfx

To build only the js part with the jspm cli (only kept for future reference)*

`jspm bundle-sfx app/bootstrap ./.tmp/scripts/app.bootstrap.build.js`

###jspm dependencies

####clean-css

You may have noticed the `npm:clean-css` in the jspm dependencies. If you do something like the following, to import a css from a module:

```
import stylesheet from './Spinner.css!';
```

At build time, you'll get the following error:

```
Error: Error: Install Clean CSS via `jspm install npm:clean-css` for CSS build support. Set System.buildCSS = false to skip CSS builds.
```

Unless you `jspm install npm:clean-css --save`