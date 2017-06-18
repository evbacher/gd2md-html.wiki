**Contents:**
* [Embedding a Google drawing](#embedding-a-google-drawing)
  * [Creating image markup for drawings](#creating-image-markup-for-drawings)
  * [Using an image as a link to the drawing](#using-an-image-as-a-link-to-the-drawing)

---

# Embedding a Google drawing

You can embed a Google drawing in a web page by referencing it as an image.

**Warning**:
Set the sharing permissions on the drawing to allow readers to view the drawing; otherwise, your readers will just see a broken image.

## Creating image markup for drawings

Replace `edit` at the end of the drawing URL with `export/png` and use it as the path to your image.

For example, if the drawing URL is `https://docs.google.com/a/google.com/drawings/d/12345/edit`, use this Markdown image syntax:

```
![drawing](https://docs.google.com/drawings/d/12345/export/png)
```
Here's a test drawing, shared publicly and included by reference:

![drawing](https://docs.google.com/drawings/d/1XhkAenK2rqeoBSJlQb0kLogNqqFRDPg9vCd72d9VmBc/export/png)

## Using an image as a link to the drawing

You can also use the drawing markup as the link title to make the image itself a link to the drawing.
For example, in Markdown:

```
[![image alt text]
(https://docs.google.com/drawings/d/12345/export/png)]
(https://docs.google.com/drawings/d/12345/edit "Click to view/edit diagram")
```

If the Markdown doesn't work, use HTML:

```
<a  href="https://docs.google.com/drawings/d/12345/edit"
title="Click to view/edit diagram">
<img src="https://docs.google.com/drawings/d/12345/export/png"
alt="image alt text"/></a>
```

<a  href="https://docs.google.com/drawings/d/1XhkAenK2rqeoBSJlQb0kLogNqqFRDPg9vCd72d9VmBc/edit"
title="Click to view/edit diagram">
<img src="https://docs.google.com/drawings/d/1XhkAenK2rqeoBSJlQb0kLogNqqFRDPg9vCd72d9VmBc/export/png"
alt="image alt text"/></a>

[![image alt text](https://docs.google.com/drawings/d/1XhkAenK2rqeoBSJlQb0kLogNqqFRDPg9vCd72d9VmBc/export/png)](https://docs.google.com/drawings/d/1XhkAenK2rqeoBSJlQb0kLogNqqFRDPg9vCd72d9VmBc/edit "Click to view/edit diagram")



