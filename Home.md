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

this searchs the extention ext.so in current working directory.
So you don't have to install wyeb.
