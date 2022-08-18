### Description
The `ws1_oauth_token_url` key is for the Access Token server to use for Oauth 2.0 authorization - a more secure and recommended replacement for Basic authentication.
See [What is OAuth - Learning the Basics](https://techzone.vmware.com/blog/what-oauth-learning-basics) and [the region-specific token URLs table](https://docs.vmware.com/en/VMware-Workspace-ONE-UEM/services/UEM_ConsoleBasics/GUID-BF20C949-5065-4DCF-889D-1E0151016B5A.html#datacenter-and-token-urls-for-oauth-20-support-2)

To use Oauth authorization to the Workspace ONE UEM server, you must provide both `ws1_oauth_client_id`, `ws1_oauth_client_secret`, and `ws1_oauth_token_url`.

#### Example Usage:
```
<key>ws1_oauth_token_url</key>
<string>https://apac.uemauth.vmwservices.com/connect/token</string>
```

**Required**: False
