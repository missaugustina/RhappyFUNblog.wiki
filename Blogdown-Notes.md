# Notes from the Blogdown Book

Link: [https://bookdown.org/yihui/blogdown](https://bookdown.org/yihui/blogdown)

## Directory Structure

### config.toml

Global settings for the site

### content/

R Markdown source files. 

Proposed CI workflow - new PR's should only contain Rmd files in this directory.

Structure is arbitrary, but "posts" are in the posts/ directory.

### public/

Generated static files, or the website. This is the stuff that needs to be copied/served to the remote host.

### static/

### themes/

Template + Web Assets = Look + Feel of site

#### archetypes/

* default.md - default template for new posts

#### layouts/

HTML Templates
* _default/ - default templates
  * single.html - single pages
    * corresponds to a Markdown document under content/
    * contains both the (YAML) metadata and content
  * list.html
  * terms.html

#### static/

Web Assets

### layouts/

## Posts

### Parameters

Each post can contain YAML params, the following are particularly useful:
* draft: true or false
* publishdate: for a future publish date
* weight: for sort order
* slug: character string for URL

### Shortcodes

Used for embedding content or fancy html things, see - https://gohugo.io/content-management/shortcodes/

```
\```{r echo=FALSE}
blogdown::shortcode('tweet', '852205086956818432')
\```
```


