Note: This a page for testing out github-Markdown formatting.

## Formatted text and soft line breaks

There's no way to detect a soft line break in a Doc using Apps Script, so if you have some bold
text with a soft line break in the middle, like this (in the Doc):

>This is a line with a soft line **break (shift-enter) here** \
>**Followed** by some more text.

The converted text looks like this:

```
This is a line with a soft line **break (shift-enter) here
Followed** by some more text.
```

But it renders fine (except there is no line break):

This is a line with a soft line **break (shift-enter) here
Followed** by some more text.