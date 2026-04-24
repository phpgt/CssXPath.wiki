Introduction
============

Both CSS selectors and XPath queries help us find elements in a document, but CSS selectors are usually easier to read and write. The challenge is that tools like `DOMXPath` expect XPath strings, not CSS selectors.

`phpgt/CssXPath` bridges that gap by translating selector syntax such as `.menu li.selected > a` into the equivalent XPath query.

What this project is for
========================

Use this repository when we want modern selector-style traversal on top of PHP's DOM tooling.

Typical use cases:

+ Implementing `querySelector`-style helpers.
+ Using CSS selectors in existing `DOMXPath` code.
+ Writing tests against HTML/XML documents with terse selectors.

> [!IMPORTANT]
> php.gt/WebEngine heavily uses the Document Object Model (DOM), and HTMLDocument functions such as `querySelectorAll()` take CSS selectors to easily traverse the document.
>
> All of the functionality within this CssXPath is automatically included within WebEngine via the [PHP.GT/Dom][dom] repository.
> 
> To use CSS selectors within WebEngine, you don't need to require this library yourself - it's included by default, so you should only ever need CssXPath if you're building your own library working with the DOM document.

Quick example
=============

```php
use DOMDocument;
use DOMXPath;
use GT\CssXPath\Translator;

$html = <<<HTML
<nav class="c-menu">
	<ul>
		<li class="selected"><a href="/blog">Blog</a></li>
	</ul>
</nav>
HTML;

$document = new DOMDocument();
$document->loadHTML($html);

$xpath = new DOMXPath($document);
$links = $xpath->query(new Translator("nav.c-menu li.selected>a"));

echo $links->item(0)?->textContent; // Blog
```

What's covered in this guide?
=============================

+ [[Quick start]]
+ [[Using with DOMDocument]]
+ [[Selector syntax]]
+ [[Attribute selectors]]
+ [[Pseudo selectors]]
+ [[HTML mode and XML mode]]
+ [[Prefixes and advanced usage]]

Support
=======

Report bugs and suggest features on the [Github issue tracker](https://github.com/PhpGt/CssXPath/issues).

---

Continue to [[Quick start]].

[dom]: https://php.gt/dom
