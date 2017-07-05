<!----- Conversion time: 5.095 seconds.


Using this Markdown file:

1. Cut and paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* gd2md-html version 1.0β
* Sun Jun 04 2017 20:57:45 GMT-0700 (PDT)
* Source doc: https://docs.google.com/open?id=1Zn4Cdp_OZ-qEbETwkG8reJY40TsZ_lDbLQL5lNKtw28

ERROR:
undefined internal link to this URL: "#heading=h.syco34spl29h".link text: Code Blocks with lang specification
?Did you generate a TOC?


WARNING:
Inline drawings not supported: look for ">>>>  GDC alert:  inline drawings..." in output.


WARNING:
You have some equations: look for ">>>>  GDC alert:  equation..." in output.

* This document has images: check for >>>>  GDC alert:  inline image link in generated source and store images to your server.
----->


<p style="color: red; font-weight: bold">>>>>  GDC alert:  ERRORs: 1; WARNINGs: 2; ALERTS: 7.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>  GDC alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>
<a href="#gdcalert2">alert2</a>
<a href="#gdcalert3">alert3</a>
<a href="#gdcalert4">alert4</a>
<a href="#gdcalert5">alert5</a>
<a href="#gdcalert6">alert6</a>
<a href="#gdcalert7">alert7</a>

<p style="color: red; font-weight: bold">>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>


# gd2md-html sample/demo doc

This page demonstrates the features of gd2md-html conversion from a Google Doc to a simple Markdown or HTML file. Note that not all Markdown renderers support all Markdown features.

**Note**: If you find any bugs, please file them at xxx. Thanks for helping to make gd2md-html better!

## Basic text

This is a paragraph.[^1] (gd2md-html also supports footnotes) A sentence with `some embedded code`. gd2md-html removes "smart quotes" from text and code to guard against cut-and-paste errors.

## Mixed code spans

gd2md-html uses Markdown for most `inline code`, but it will also handle mixed code spans like this: <code>$ ls -l <strong><em>filename</em></strong></code>, by using HTML markup.

## Lists

gd2md-html supports numbered lists, ordered lists, and definition lists.

### Numbered lists

Here is a numbered list:



1.  Item one.
1.  Item two.

### Ordered lists

And here is a bullet list:



*   A list item without any punctuation
*   A list item with an embedded command: `blaze build -c opt --copt=-mavx //learning/deepmind/dm_python`
*   Some mixed-font code: <code>ls -l <em>filename</em></code>. Followed by some normal text.Definition lists

gd2md-html supports basic definition lists consisting of one or more terms followed one or more definition paragraphs.

### Lists with code blocks

You can have a code block within a list item, as long as you indent the code  (in the Doc) the same amount as the list: 



*   A text item, followed by a code block that's indented and should be part of this item:

    ```
    // A comment.
    some code;
      callFunction();
    ```


*   Another item.
    *   A nested list item with a command:

        ```
        $ cat file | grep dog | wc

        ```


### Definition lists {#definition-lists}

Because Google Docs does not have a definition list element, gd2md-html uses a simple but explicit syntax that is similar to the kramdown syntax for definition lists:


```none
?term on a line by itself (starting with a question mark)
:Definition preceded by a colon.
```



### Definition list examples {#definition-list-examples}


```none
? term
: Definition here.

?term1
?term2
: First paragraph of definition.
: Second paragraph of definition.
```


renders as:



term
:  Definition here.

term1
term2
:  First paragraph of definition.
:  Second paragraph of definition.

A term that has some ***crazy formatting*** and `characters` (not recommended)//.
:  Definition of crazy term.





But a definition term cannot be empty:

?


<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  GDC alert: Definition &darr;&darr; outside of definition list. Missing preceding term(s)? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


: Empty term above causes an error here.
## Code blocks

A code block (note that by default, gd2md-html does *not* add language descriptors to code blocks, but see 

<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>  GDC alert: undefined internal link (link text: "Code Blocks with lang specification"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>> </span></p>

[Code Blocks with lang specification](#heading=h.syco34spl29h)):


```
package main

import "fmt"

func main() {
	fmt.Println("Hello, 世界")
}
```


A single-cell table also becomes a code block:


```
#include<stdio.h>
main()
{
    printf("Hello World");
}
```


If you have any smart quotes in `"code"` or code blocks, gd2md-html removes them during the conversion:


```
func main() {
	fmt.Println("Why would you do this?")
}
```


## Code blocks with lang specification

gd2md-html supports an optional lang specification on the first line of the code sample (in the Doc source). The syntax is: <code>lang: <em>langspec</em></code>

For example, here is a code block that specifies `lang: none` on the first line:


```none
package main
import "fmt"

func main() {
	fmt.Println("Hello, 世界")
}
```


This also works in single-cell tables: here's one that specifies `lang: java` on the first line:


```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World");
    }
}
```


## Tables

A table:


<table>
  <tr>
   <td>Some text.
   </td>
   <td><code>some code</code>
<p>
<code>  var i = 0;</code>
   </td>
  </tr>
  <tr>
   <td>More text.
   </td>
   <td>A list:<ul>

<li><a href="https://en.wikipedia.org/wiki/Mozzarella">mozzarella cheese</a></li></ul>

   </td>
  </tr>
</table>


You can also merge columns and rows in tables:


<table>
  <tr>
   <td colspan="3" ><strong>This row merges the first three columns.</strong>
<p>
one
   </td>
   <td>four
   </td>
  </tr>
  <tr>
   <td>one
   </td>
   <td>two
   </td>
   <td rowspan="2" ><strong>These two rows are merged</strong>
<p>
three
   </td>
   <td>four
   </td>
  </tr>
  <tr>
   <td>one
   </td>
   <td>two
   </td>
   <td>four
   </td>
  </tr>
</table>


## Links

Some regular URL links:



*   [http://www.google.com/](http://www.google.com/)
*   [https://fivethirtyeight.com/](https://fivethirtyeight.com/)

Some links with titles:



*   [Jason Kottke's blog](http://kottke.org/)
*   [Bean Road](https://beanroad.blogspot.com/)

## Images

A plain image:



<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>  GDC alert: inline image link here (to images/gd2md-html: ed.bacher0.jpg). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>> </span></p>


![alt_text](images/gd2md-html-ed.bacher0.jpg)


Note that the image link will be broken until you store the image file on your server (you can use the option to store a zip file of images to your My Drive, then copy the image file(s) to your server) and adjust the path and width if necessary.

Here's an example where we've stored the image after converting the doc:



<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>  GDC alert: inline image link here (to images/gd2md-html: ed.bacher1.jpg). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>> </span></p>


![alt_text](images/gd2md-html-ed.bacher1.jpg "image_tooltip")


Tip: You can limit the width of an image in Markdown by adding (for example) `{width="75%"}` after the link markup (if your Markdown engine supports such syntax). For HTML, just add a `width="75%"` attribute to the `img` tag.

## Drawings

Google Docs does not (yet) provide an API for accessing the data in a Google Drawing. If you have an inline drawing, gd2md-html will warn and provide an alert in the converted output:



<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>  GDC alert: inline drawings not supported directly from Docs. You may want to copy the inline drawing to a standalone drawing and export by reference. See <a href="https://github.com/evbacher/gd2md-html/wiki/Google-Drawings-in-Markdown"</a> for details. The img URL below is a placeholder. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>> </span></p>


![drawing](https://docs.google.com/a/google.com/drawings/d/12345/export/png)

You can display Google Drawings by reference. See [Google Drawings by reference](https://github.com/evbacher/gd2md-html/wiki/Google-Drawings-by-reference) for details.

Here's an example where we've referred to a drawing by reference (after converting):



<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>  GDC alert: inline drawings not supported directly from Docs. You may want to copy the inline drawing to a standalone drawing and export by reference. See <a href="https://github.com/evbacher/gd2md-html/wiki/Google-Drawings-in-Markdown"</a> for details. The img URL below is a placeholder. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>> </span></p>


![drawing](https://docs.google.com/a/google.com/drawings/d/12345/export/png)

Tip: For any drawing that you display by reference, be sure to change the permissions to make it viewable by anyone with the link.

## Equations

If you insert an equation using Google Docs, gd2md-html will warn and insert an alert message in the output. However, if your target publishing platform supports LaTeX equations, you can use LaTeX syntax directly.

A Google Docs equation:





<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>  GDC alert: equation: use MathJax/LaTeX if your publishing platform supports it. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>> </span></p>




<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>  GDC alert: Definition term(s) &uarr;&uarr; missing definition? Or just a sentence missing terminal punctuation? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>> </span></p>






A LaTeX equation:


```
$$e^{i\pi } = -1$$
```


renders as:

$$e^{i\pi } = -1$$

## Right-to-left text

A few Arabic words هذه فقرة تجريبية inside an English paragraph:

They should appear as in this RTL paragraph:

<p dir="rtl">
هذه فقرة تجريبية </p>


## Bugs

See xxx for current open bugs. If you have a new bug or feature request, xxx. Thanks for helping to make gd2md-html better!


<!-- Footnotes themselves at the bottom. -->
## Notes

[^1]:
     gd2md-html supports footnotes!
