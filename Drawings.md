
# Embedding a Google drawing by reference

You can embed a Google drawing as a Markdown image.

**WARNING**: Set the sharing permissions on the drawing to allow readers to view the drawing; otherwise, your readers will just see a broken image.

Replace `edit` at the end of the URL with `export/png` and use it as the path to your image.

For example, if the drawing URL is `https://docs.google.com/a/google.com/drawings/d/12345/edit`, use this Markdown image syntax:

```
![drawing](https://docs.google.com/a/google.com/drawings/d/12345/export/png)
```
Here's a test drawing, shared publicly and included by reference:

![drawing](https://docs.google.com/a/google.com/drawings/d/1v7N_UijbB-itg58P-zRG7gWOQJpWDkHCMn6KwEU-S88/export/png)