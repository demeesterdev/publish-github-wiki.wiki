<!-- hasConfig --><!-- doNotPublish -->
# Publishing wiki pages to static pages
This page explains how deployment to static pages is done and contains the configuration files used for deployment.

## Publishing steps.

Every time this wiki gets updated it trigger a GitHub workflow, [`azure-static-web-apps-from-wiki.yml`](https://github.com/demeesterdev/publish-github-wiki/blob/main/.github/workflows/azure-static-web-apps-from-wiki.yml), that publishes this wiki.
The workflow contains the following actions:
- Clones this wiki
- find the markdown page containing the config tag
  - the config tag is specified by on a file with `<!-- hasConfig -->` on its first line.  
    This file has this tag, but it is normally not visible as it's a HTML comment.
- read mkdocs config from the file by reading a config block tagged with `mkdocs.yml`
  - this code block can be found in this file under [mkdocs config](#mkdocs-config)
- exclude all pages that shouldn't be published. 
  - pages containing `<!-- doNotPublish-->` are recognized as pages that should not be published. 
    this page has this tag as it is not needed when published.
- reads filenames, parse them to page title, write title to [page meta-data](https://www.mkdocs.org/user-guide/writing-your-docs/#meta-data).
- finds homepage filename from the config file by reading a config block tagged with `homepage`
  - this code block can be found in this file under [home page name](#home-page-name)
- renames the homepage file to `index.md` to match mkdocs parsing.
- build site with mkdocs
- publish to static web app.

This workflow needs an Azure Static Web App available and the publishing key to be available as workflow secret `AZURE_STATIC_WEB_APPS_API_TOKEN`

## home page name

This code block contains the filename of the homepage for the published site.

```homepage
Welcome.md
```

## mkdocs config

this code block contains the mkdocs config as used by the pipeline

```mkdocs.yml
site_name: Publishing a github wiki as site
site_url: https://example-published-github-wiki.demeester.app/
theme:
  name: readthedocs
plugins:
  search: {}
markdown_extensions:
  meta: {}
  tables: {}
  fenced_code: {}
  toc:
    permalink: True
```

## static web app config

This code block contains the static web app config used when deploying.
For information on this configuration file see [Configure Azure Static Web Apps](https://docs.microsoft.com/en-us/azure/static-web-apps/configuration).

If you want to lock down your static web app, see [Lock down static web app](#lock-down-static-web-app)

```staticwebapp.config.json
{
  "auth": {
    "identityProviders": {
      "azureActiveDirectory": {
        "registration": {
          "openIdIssuer": "https://login.microsoftonline.com/9188040d-6c67-4c5b-b112-36a304b66dad/v2.0",
          "clientIdSettingName": "AZUREAD_CLIENT_ID",
          "clientSecretSettingName": "AZUREAD_CLIENT_SECRET"
        }
      }
    }
  },
  "responseOverrides": {
    "401": {
      "statusCode": 302,
      "redirect": "/login?post_login_redirect_uri=.referrer"
    },
    "404": {
      "rewrite": "/",
      "statusCode": 404
    }
  },
  "routes":[
    {
      "route": "/login",
      "allowedRoles": ["anonymous"],
      "rewrite": "/.auth/login/github"
    },    
    {
      "route": "/.auth/*",
      "allowedRoles": ["anonymous"]
    },
    {
      "route": "/logout",
      "redirect": "/.auth/logout"
    },
    {
      "route": "/shielded/*",
      "allowedRoles": ["authenticated"]
    }
  ]
}
```

### Lock down static web app

If you want to lock down your web app so that nobody except a specific tenant can see our pages, we need to edit the webapp config as showed above.
1. Replace `9188040d-6c67-4c5b-b112-36a304b66dad` in the config with your tenant ID.
  - `9188040d-6c67-4c5b-b112-36a304b66dad` is the tenant ID for the Microsoft account tenant.
2. add a route to the end of our route list saying `"route": "/*"` can only be reached with `"allowedRoles": ["authenticated"]`
3. add application settings to the static web app in azure, see [Configure a custom identity provider](https://docs.microsoft.com/en-us/azure/static-web-apps/authentication-custom?tabs=aad#configure-a-custom-identity-provider) for more information.
4. lock down other authentication mechanisms. 
  - set the route `/login` to redirect to `/.auth/login/aad`.
  - add routes after the `/login` route to block other providers.
    For more information, visit [Block an authentication provider](https://docs.microsoft.com/en-us/azure/static-web-apps/authentication-authorization?tabs=invitations#block-an-authentication-provider)


