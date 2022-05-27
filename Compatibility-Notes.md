This format must have compatibility with existing PDF readers.

# Compatibility Options

## 1. Defining a new format that's a subset of PDF functionality

This page is an attempt at doing that: https://en.m.wikipedia.org/wiki/Document_Structuring_Conventions

This would require really learning postscript.

## 2. Define new functionality that is safely ignored by legacy PDF readers

### 2.a.

Have the new format somehow be an extension of postscript, with the new features written in a way that PDF readers ignore.

### 2.b.

Embed the new format inside an ignored section of the pdf document, but in a place that expdf readers can read.

There is an issue here, because we can't be sure that the two copies are in sync. For this reason we might need some kind of checksum header that is only written by expdf writers, so that expdf readers can detect if only the pdf part of the document has been modified.

# Helpful Tools

- https://github.com/wkhtmltopdf/wkhtmltopdf - Could be used to generate the PDF version of the document.
