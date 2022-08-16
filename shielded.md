# Protected page

after publication this page should be shielded.
in the static web app config the route `/shielded` is only accesible when authenticated.

as such static web apps tries to return a `401`, redirects to `/login` and redirects again to `/.auth/login/github`

you can only view this page after logging in on github.
see the [static web app config](https://github.com/demeesterdev/publish-github-wiki/wiki/Publishing-wiki-as-site#static-web-app-config) for more information