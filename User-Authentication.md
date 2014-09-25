## Datawake Authentication

The datawake uses google authentication to validate users and matches user email addresses with a local database to find each users organization.  Users can only access data collected for their own organization.

**By default authentication is turned OFF** and a single mock user (John Doe) is provided.  To enable authentication you must do the following.

1. First do some background reading on using OAuth with google [Using OAuth 2.0 for Login](https://developers.google.com/accounts/docs/OAuth2Login)
2. Set up a project with google as recommended in step 1. You'll have to set up a client id for the forensic view (and set that client id in the forensic/index.html google-singin-clientid meta field). You'll also need to setup a client ID for the chrome plugin and set that in the manifest.json file.  Details for these steps are included in Google's documentation.
3. Under util/datawaketools edit your datawakeconfig.py file to set MOCK_AUTH = False
4. Re-build datawaketools by running python setup.py install from the util directory.
5. For the datawake extension replace js/singin.js with js/prod_singin.js
6. For the forensic view edit forensic/index.html.  Add your google client-id and edit the script near the top of the file to read..
```
<script type="text/javascript">
    (function() {

        authHelper.setOnLoggedIn(function(){
            //once a session is established on the datawake server refresh the view
            refreshForensicView()
        })

        /* comment out for google auth 
        authHelper.onSignInCallback({'access_token':'123456'})
        */

        /* comment in to enable google auth auth */
        var po = document.createElement('script');
        po.type = 'text/javascript'; po.async = true;
        po.src = 'https://apis.google.com/js/client:plusone.js?onload=render';
        var s = document.getElementsByTagName('script')[0];
        s.parentNode.insertBefore(po, s);
        
    })();

    function onSignInCallback(authResult) {
        authHelper.onSignInCallback(authResult);
    }
</script>
```

Finally for the chrome extension you'll have to add oath to the manifest.json
```
   "oauth2": {
        "client_id": "your client id here",
        "scopes": ["https://www.googleapis.com/auth/plus.login","https://www.googleapis.com/auth/userinfo.email"]
    },
```


