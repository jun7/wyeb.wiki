# tips

Adding following command to menu makes quick search / open of selected
text

	wyeb newselection ""

Also 'newselection' accepts values of the search section of the conf.
Following command means search selection text in urban dictionary

	wyeb newselection u


### http_proxy
If you want change it par process.

	sh -c 'http_proxy=http://foo:9999/ wyeb'


### jscallback

	wyeb "$SUFFIX" jscallback "`cat foo.js`" "sh -c 'echo \$JSRESULT'"


### debug

	export DEBUG=1
	make
	...

this searches the extention ext.so in current working directory.
So you don't have to install wyeb.

### Updating
main.conf's keys are added often when wyeb is updated. then
open a wyeb's window and open conf dir.
rename main.conf and click the wyeb's window.
then main.conf being added new keys will be created.

#### for menu dir
rename the menudir. right click the wyeb's window.
then copy files from renamed dir to created menu dir if you added files.