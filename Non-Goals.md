# 1. Read existing PDFs

Reading existing PDFs is terrible. Postscript is turing complete, and it's basically a program that's run to generate a rendered document.

From: https://en.wikipedia.org/wiki/Document_Structuring_Conventions

> The need for a structuring convention arises since PostScript is a [Turing-complete](https://en.wikipedia.org/wiki/Turing_completeness) programming language. There is thus no guaranteed method — short of actually printing the document — to do things like determining how many pages long a given document is or how large a given page is, or how to skip to a particular page.

If something that can work with expdfs wants to display pdfs for the purposes of the user experience, they can use existing tools.

# 2. Read expdfs edited by a normal PDF editor

Same reasons as #1, but with the added issue of corruption. If a normal pdf editor edits a file, any expdf reader should fail, probably with some kind of checksum failure.