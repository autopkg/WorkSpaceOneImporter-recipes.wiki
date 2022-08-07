### Description
The `ws1_import_new_only` key can be set to `false` to upload the latest version of packages, package info plists, and package icons from a Munki repo into WorkSpace ONE.

Defaults to `true` - meaning only if a set of files was imported into Munki in this session, it will be uploaded to WorkSpace ONE.

**NOT IMPLEMENTED YET, only a version imported into Munki in the current session can be used**

#### Example Usage:
```
<key>ws1_import_new_only</key>
<string>false</string>
```

**Required**: False
