# gd2md-html docs

Welcome to the gd2md-html docs!

## Embedding a drawing by reference

You can embed a Google drawing as a Markdown image.

**WARNING**: Set the sharing permissions on the drawing to allow readers to view the drawing; otherwise, your readers will just see a broken image.

Replace edit at the end of the URL with export/png or export/svg and use it as the path to your image.

For example, if the original URL is `https://docs.google.com/a/google.com/drawings/d/12345/edit`, the Markdown image syntax will look like:

```
![drawing](https://docs.google.com/a/google.com/drawings/d/12345/export/png)
```
Here's a test drawing, included by reference:

![drawing](https://docs.google.com/a/google.com/drawings/d/1v7N_UijbB-itg58P-zRG7gWOQJpWDkHCMn6KwEU-S88/export/png)
