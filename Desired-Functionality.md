## Document Traversal

- Each element should have a unique ID.
- It should be possible to "walk" the entire document, iterating the elements in a well defined order.
    - This order could just be `y' > y, x' > x` (top to bottom, left to right), where every element is simply a sibling of the elements before and after it.

## Extraction

- It should be easy to extract all information about a particular element.
    - This might be covered by the "Document Traversal" functionality, but this also might require attaching more information to the elements themselves that would otherwise be scattered throughout the document.

## Self Contained

- The document should not require, or pull in any external resources to be viewed. 
- This also relates to things like being able to meaningfully digitally sign it: https://www.techtarget.com/searchsecurity/answer/Can-an-HTML5-document-with-a-digital-signature-be-authenticated

## Secure

- No obviously insecure operations should be allowed, like [network requests](https://community.adobe.com/t5/acrobat-sdk-discussions/how-to-enable-net-soap-soap-in-pdf-to-work-in-adobe-reader-2018-without-methodnotallowed/td-p/9913680) from within the document.
- Design this with an eye towards make it difficult to cause memory corruption: https://nvd.nist.gov/vuln/detail/CVE-2020-13547
- Also see: https://security.stackexchange.com/questions/246089/what-pdf-file-format-alternative-should-i-choose-if-i-am-looking-for-more-securi

## Customization

- The viewer should be able to apply arbitrary styles to a pdf, and maybe arbitrary transformations.

## Accessible

- The output should be accessible by default, and hard to make inaccessible.
    - See [this post](https://www.matuzo.at/blog/2022/please-stop-disabling-zoom/) about how disabling zoom makes sites inaccessible for low vision people, for example.