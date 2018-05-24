![](https://deanebarker.github.io/Denina-Sharp/images/denina-logo.png)

## What is Denina?

Denina is a text processing language designed to allow a non-technical CMS editor to (1) acquire text content from external sources, (2) transform/modify the content, and (3) output the content for site visitors to consume. The stated intention of Denina (from <a href="http://gadgetopia.com/post/9249">this blog post</a>) is to allow a controlled level of scripting to editors in a content management system (CMS).

Denina executes with controlled access to resources, therefore allowing "sandboxed" scripting capabilities for content editors within their content management systems. The [current core implementation](/deanebarker/Denina-Sharp) was developed as an independent library (a C# DLL) which can be used in anything from a website to a command line application.

There is currently [[a CMS implementation for Episerver|Episerver Script Block]].

## What is a "text pipeline"?

A pipeline is a series of filters, processed in sequential order. In most cases, the output from one filter is the input to the filter immediately following it. Text is passed "down the line," and is usually modified during each step, coming out the other end in a different form than when it started.

In some cases, you will provide text for Denina to start with (you "throw text down the pipe"). In other cases, the first operation in a script acquires text from an external source for successive operations to modify.

## How do I learn about Denina?

There are two "levels" on which Denina operates.

* [[Denina for Developers]]    
Developers will implement Denina into their CMS, to allow editors to execute scripts.
* [[Denina for Editors]]    
Editors will work with Denina commands to generate output.