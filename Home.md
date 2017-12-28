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

	wyeb "$SUFFIX" unset ""
	wyeb "$SUFFIX" set script
	wyeb "$SUFFIX" jscallback "`cat foo.js`" 'sh -c "echo $JSRESULT"'
	wyeb "$SUFFIX" set "$CURRENTSET"
The set:script in the conf disables java script in default. so have to change it.

### debug

	export DEBUG=1
	make
	...

this searches the extention ext.so in current working directory.
So you don't have to install wyeb.

### Updating
main.conf's keys are added often when wyeb is updated.
Basicary lacking keys are not a problem,
though if you want to use new keys following steps are usefull.
Open a wyeb's window and open conf dir.
Rename/remove main.conf and click the wyeb's window.
Then main.conf being added new keys will be created.

#### for menu dir
Rename the menudir. Right click the wyeb's window.
Then copy files from renamed dir to created menu dir if you've added files.

### How to enable Icon of links of the main page
1. main.conf > boot > enablefavicon=true
2. reboot the wyeb
3. main.conf > set; > linkformat=\[!\[](%s) %.40s](%s)
4. main.conf > set; > linkdata=ftu
5. bookmark pages

### Range Mode
tohintrange accepts enter key just after start of range settle. So hintrangemax of the
set and it make less type.
