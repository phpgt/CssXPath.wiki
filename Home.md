Introduction
------------

Both CSS selectors and XPath queries achieve the same goal: obtaining a reference to one or more elements within a document, by using a "locator" string, but CSS selectors are generally simpler than XPath queries, and with their widespread use within web browsers for styling content, CSS selectors are typically understood by a lot more developers.

Some tools, such as PHP's `DOMDocument`, require the use of XPath queries to traverse the trees of elements. So in order to be able to use CSS selectors within a DOM Document, a CSS selector needs to be translated into an XPath query. This is exactly what PhpGt/CssXPath does.

Comparing CSS selectors with equivalent XPath queries
-----------------------------------------------------

| CSS                                | XPath                               |
|------------------------------------|-------------------------------------|
| `p`                                | `.//p`                              |
| `form label>span`                  | `.//form//label/span`               |
| `body>header nav li>a`             | `.//body/header//nav//li/a`         |
| `.create-new button[value=submit]` | `.//*[contains(concat(" ",normalize-space(@class)," ")," create-new ")]//button[@value="submit"]` |