### Description
The `force_import` key can be used to upload the set of packages, package info plists, and package icons from a Munki repo into WorkSpace ONE regardless if the software title and version was present already.

Defaults to `false` - meaning import will be performed only if the software title and version does not exist in WorkSpace One yet.

**NOT IMPLEMENTED YET**

#### Example Usage:
```
<key>force_import</key>
<string>true</string>
```

**Required**: False
