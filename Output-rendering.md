## HTML

* Hugo with its AsciiDoc support (with Asciidoctor)?  :-)
* Jekyll AsciiDoc Plugin
* [Quire](https://quire.getty.edu/) and its [Community Showcase](https://quire.getty.edu/community/community-showcase/).  Some support for [interactive maps](https://quire.getty.edu/documentation/maps/) based on Hugo.  Does Quire support AsciiDoc?

Some examples, with automatic Table of Contents on the side, and with built-in search:

* [ReSpec Documentation](https://respec.org/docs/) used by W3C
* [DocuAPI theme with Hugo](https://themes.gohugo.io/themes/docuapi/), see [demo](https://docuapi.netlify.app/)

## PDF

[How to convert asciidoc to pdf? - Stack Overflow](https://stackoverflow.com/questions/50477523/how-to-convert-asciidoc-to-pdf)

1. **AsciiDoc** → _Asciidoctor.js_ → **HTML** → _wkhtmltopdf_ → **PDF**  
   (Ctrl+Shift+P, select "AsciiDoc: Export document as PDF", from Visual Studio Code: asciidoctor.asciidoctor-vscode)
1. **AsciiDoc** → _Asciidoctor PDF → **PDF**  
   (Ctrl+Shift+P, select "AsciiDoc: Export document as PDF", from Visual Studio Code: asciidoctor.asciidoctor-vscode, with setting "Use_asciidoctorpdf" turned on)
1. [Asciidoctor PDF](https://asciidoctor.org/docs/asciidoctor-pdf/) (using [Prawn](https://prawnpdf.org/manual.pdf))
1. **AsciiDoc** → _Asciidoctor or AsciiDoc_ → **DocBook** → _DocBook XSL and [Apache FOP](http://xmlgraphics.apache.org/fop/)_ → **PDF**  
   ([asciidoctor/asciidoctor-fopub: A portable DocBook-to-PDF build command that wraps DocBook XSL and Apache FOP](https://github.com/asciidoctor/asciidoctor-fopub))
1. **AsciiDoc** → _Asciidoctor or AsciiDoc_ → **DocBook** → _dblatex_ → **PDF**
1. If [Quire](https://quire.getty.edu/) works, use its PDF generation method?  (with PrinceXML?)

To do: To test and compare.

## More explorations (to be sorted)

* [Antora](https://antora.org/) solves the problem of writing `AsciiDoc` distributed over multiple repositories by introducing a component concept and providing a generator that merges the multiple sources automatically
* Jekyll, Hugo, etc.

Links (To be sorted)

* [antora vs hugo - Google Search](https://www.google.com/search?q=antora+vs+hugo&rlz=1C1GCEA_enCA968CA968&oq=antora+vs+hugo&aqs=chrome..69i57.2415j0j7&sourceid=chrome&ie=UTF-8)
* [Antora 101: The Three Core Concepts You Need To Know To Use It Fully - Matthew Setter](https://matthewsetter.com/antora/three-core-concepts/)
* [Antora vs Hugo | Static Site Generator Comparisons](https://staticinsights.s3.amazonaws.com/antora-vs-hugo)
* [What static site generator do you use? | Lobsters](https://lobste.rs/s/javp7g/what_static_site_generator_do_you_use)
* [Zola](https://www.getzola.org/)
* [Get Hugo to render (nice) Asciidocs | Andreas' Blog](https://blog.anoff.io/2019-02-17-hugo-render-asciidoc/)
* [Converting existing AsciiDoc into an Antora project | Andreas' Blog](https://blog.anoff.io/2019-02-15-antora-first-steps/)
* [arc42 - arc42](https://arc42.org/)