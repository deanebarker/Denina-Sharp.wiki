This started out as a simple project to allow editors to include the contents of a text file within Episerver content.

That CMS provides "blocks," which are reusable content elements. I wrote a simple block into which an editor could specify the path to a file on the file system. The block would read the contents of the file and dump it into the page. It was essentially a server-side file include for content editors.

Then I got to thinking (always dangerous) that some files might need to have newlines replaced with BR tags, and how would I specify that? And what if the file wasn't local? How would I specify a remote file? And what if it was XML -- could I specify a transform?

And the idea of a text filter pipeline was born. To support this, I needed to come up with language constructs, and that's when I started parsing commands. And then I found I could enable some really neat functionality by tweaking and tuning and making small changes.

And when the snowball finally came to a rest at the bottom of the hill, you had, well, this.

There is some precedent here:

* Wikipedia [allows scripting in Lua](https://en.wikipedia.org/wiki/Wikipedia:Lua)
* Mindtouch has supported something they call [Dekiscript](https://success.mindtouch.com/Documentation/Scripting/02_DekiScript_Examples) for years
* Drupal has always allowed some editorial/administrative [PHP scripting](https://www.drupal.org/documentation/modules/php) (though, not sandboxed)

The constant challenge with this type of project is knowing when to stop. At what point are you simply inventing a new programming language? When do you cross the line from simple and useful to pointless and redundant? And when do you cross another line into something which is potentially dangerous in the hands of non-programmers?

Consider some of the examples -- they really have nothing to do with text filtering. The pipeline is executed without input, the XML is obtained in the first step, and content is extracted then formatted. In this case, we're not filtering at all. We're really edging into a simplistic procedural programming language. How far is too far? At what point does [Alan Turing roll over in his grave](http://stackoverflow.com/questions/7284/what-is-turing-complete)?

I don't have an answer for that (hell, we may have crossed the line already). I leave it to you to judge.

Implement with care. Happy Filtering.

[Deane Barker](http://linkedin.com/deane)    
January 2015

## The Name

This project is named for one of the most demanding content editors I've ever done work for.

Mike Denina ("duh-nee-nah" -- it's Filipino; also, not his real first name) was a content manager on an Episerver installation, and he wanted as much technical editorial power as I would allow him to have. Mike was a gifted content manager, and, although he was always working toward benevolent ends, there wasn't a knob he didn't want to turn or a switch he didn't want to flip.

During the conception and initial development of this project, Mike Denina was my use case -- he was the persona in my head while I was putting this all together.

Denina is named in his honor.