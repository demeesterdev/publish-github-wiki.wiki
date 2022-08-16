<!-- hasConfig --><!-- doNotPublish -->
# Publishing wiki pages to static pages
This page explaines how deployment to stic pages is done and contains the configuration files used for deployment.

## Publishing steps.

Every time this wiki gets updated it trigger a github workflow, [`azure-static-web-apps-from-wiki.yml`](https://github.com/demeesterdev/publish-github-wiki/blob/main/.github/workflows/azure-static-web-apps-from-wiki.yml), that publishes this wiki.
The workflow contains the following actions:
- Clones this wiki
- find the markdown page containing the config tag
  - the config tag is specified by on a file with `<!-- hasConfig -->` on its first line.  
    this file has this tag, but its normally not visible as it's a HTML comment.
- read mkdocs config from the file by reading a config block tagged with `mkdocs.yml`
  - this codeblock can be found in this file under [mkdocs config](#mkdocs-config)
- exclude all pages that shouldn't be published. 
  - pages containing `<!-- doNotPublish-->` are recognized as pages that should not be published. 
    this page has this tag as it is not needed when published.
- reads filenames, parse them to page title, write title to [page meta-data](https://www.mkdocs.org/user-guide/writing-your-docs/#meta-data).
- finds homepage filename from the config file by reading a config block tagged with `homepage`
  - this codeblock can be found in this file under [home page name](#home-page-name)
- renames the homepage file to `index.md` to match mkdocs parsing.
- build site with mkdocs
- publish to static webapp.

This workflow needs an Azure Static Web App available and the publish key to be available as workflow secret `AZURE_STATIC_WEB_APPS_API_TOKEN`

## home page name

This codeblock contains the filename of the homepage for the published site.

```homepage
Welcome.md
```

## mkdocs config

this codeblock contains the mkdocs config as used by the pipeline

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

static web app config is currently programmed in the github workflow.  
it is possible to read it from this file as well. This is future work