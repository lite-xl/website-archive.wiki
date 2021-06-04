## Introduction

This wiki has the purpose to document the Lite XL project website and give
references and rules for maintenance.

The wiki is built with [Gollum] which uses `Git` as content management
like the website.
At the time of writing, unlike the desktop version, this one doesn't seem to
support subdirectories, so please use prefixes in page names like `LiteXL-`
or `Site-` for different contexts.

To look the file structure and/or read the content locally:

```
git clone https://github.com/lite-xl/lite-xl.github.io.wiki.git
```

## Lite XL Website

The `master` branch is used for the website source files written in [Markdown]
format and [Liquid] language, which are used by [Jekyll],
the static pages website generator created and used by GitHub for hosting
project' websites.

[Gollum]:   https://github.com/gollum/gollum/
[Jekyll]:   https://jekyllrb.com/
[Liquid]:   https://shopify.github.io/liquid/
[Markdown]: https://daringfireball.net/projects/markdown/syntax
