#Reminder

This part is only to keep track of some infos that may not be relevant anymore since jspm evolves fast, but might help me or other people in the long run.

####About jspm

A major update has been done for the v0.17.0, so to be working with the versions to be, I've upgraded jspm :

* upgrade jspm to the current latest 0.18.2 - major upgrade was [v0.17.0](https://github.com/systemjs/systemjs/releases/tag/0.17.0)
* upgrade [jspm-cli to the latest beta](https://github.com/jspm/jspm-cli/releases/tag/0.16.0-beta) (so that it would be in sync) :
	* `npm install -g jspm@beta`
	* `jspm init`
	* `jspm install`
	* note : I restarted with a blank config (it became much thiner)

####jspm bundle-sfx

To build only the js part with the jspm cli (only kept for future reference)*

`jspm bundle-sfx app/bootstrap ./.tmp/scripts/app.bootstrap.build.js`