# Protected page

after publication this page should be shielded.
in the static web app config the route `/shielded` is only accesible when authenticated.

as such static web apps tries to return a `401`, redirects to `/login` and redirects again to `/.auth/login/github`

you can only view this page after logging in on github.
see the [static web app config](https://github.com/demeesterdev/publish-github-wiki/wiki/Publishing-wiki-as-site#static-web-app-config) for more information

if you want to logout use this link:  
[LOGOUT](https://example-published-github-wiki.demeester.app/.auth/logout?post_logout_redirect_uri=https%3A%2F%2Fexample-published-github-wiki.demeester.app%2F.auth%2Fpurge%2Fgithub)

To prevent the platform from providing personally identifying information information on future requests to this app, submit a request to the following URL:  
[PURGE identifying information to this app](https://example-published-github-wiki.demeester.app/.auth/purge/github)

To remove personally identifying information from the Azure Static Web Apps platform, and prevent the platform from providing this information on future requests, submit a request using this link:  
[PURGE identifying information from platform](https://identity.azurestaticapps.net/.auth/purge/github)