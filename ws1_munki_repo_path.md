### Description
The `ws1_munki_repo_path` key specifies where your Munki Repo is that contains the directories such as `pkgs` and `pkgsinfo`, which are used during the WorkSpace ONE Import process.

## Deprecated: no longer needed, Autopkg can find this in environment setting for Munki

#### Example Usage:
```
<key>ws1_munki_repo_path</key>
<string>/Volumes/munki_repo</string>
```
This would point to the root of Munki repo that is mounted from another server.

**Required**: False
