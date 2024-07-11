### Description
The `ws1_app_versions_to_keep` key specifies he number of versions of a particular app to keep in WorkSpace ONE.

See also [[ws1_app_versions_to_keep_default]] and  [[ws1_app_versions_prune]]

NB - please make sure to provide the input variable as type string in the recipe override, using an integer will result in a hard to trace runtime error ***\'expected string or bytes-like object\'***

<br>

#### Example Usage:

in yaml format, as part of a recipe override for Chrome
````
Identifier: local.ws1.GoogleChrome
Input:
     ws1_app_versions_to_keep: '7'
````

<br>
<br>
In plist format:

````
...
<key>ws1_app_versions_to_keep</key>
<string>5</string>
...
````

<br>
<br>

**Required**: False, you can leave it at the default setting of '5'
