_Part 2a of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial._

In this part, we'll get acquainted with how to parse HTML in Factor and also how to manage state.

Factor's HTML parsing vocab exists at [`html.parser`](http://docs.factorcode.org/content/vocab-html.parser.html). Here is a minimal usage example:

```factor
IN: scratchpad USE: html.parser
IN: scratchpad "<div>Hello!</div>" parse-html .
V{
    T{ tag { name "div" } { attributes H{ } } }
    T{ tag { name text } { text "Hello!" } }
    T{ tag { name "div" } { attributes H{ } } { closing? t } }
}
```
[`parse-html`](http://docs.factorcode.org/content/word-parse-html,html.parser.html) is a very straightforward verb that takes a html string and outputs a [vector](http://docs.factorcode.org/content/article-vectors.html) consisting of tag tuples. Each tag is either an opening tag, a text node or a closing tag.

Suppose we want to use this verb to convert random html to plain text.
```factor
IN: scratchpad "<p>Hello <b>World!</b></p>" 
IN: scratchpad parse-html [ text>> dup "" ? ] map concat print
Hello World!
```
Works fine so far! Let's try a more difficult example.
```factor
IN: scratchpad "<p>Hello \n<b>World!</b></p>" 
IN: scratchpad parse-html [ text>> dup "" ? ] map concat print
Hello 
World!
```
See what I did there? I added the newline character to the end of "Hello " which of course just get printed verbatim. That's not right; newline characters should not be rendered as line breaks according to the HTML specification. Can we fix the problem? Sure, just remove the `\n` character from the resulting string:

```factor
IN: scratchpad USE: splitting
IN: scratchpad "<div>Hello \n<b>World!</b></div>" 
IN: scratchpad parse-html [ text>> dup "" ? ] map concat "\n" "" replace print
Hello World!
```
Let's try a third example, this time involving the [`<pre>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/pre) tag:
```factor
IN: scratchpad "<pre>One\nTwo</pre>" parse-html 
IN: scratchpad [ text>> dup "" ? ] map concat "\n" "" replace print
OneTwo
```
Here the line break should be preserved. The output should have been:
```
One
Two
```
If we leave the line breaks in, text in div tags aren't displayed correctly. But if we take them out the pre tags look bad. What we need is a way to implement these rules:

* If the text is inside a `<div>` tag, remove the line breaks.
* If the text is inside a `<pre>` tag, preserve them.

## Recording Tag Paths
The tag vector `parse-html` spits out isn't enough to answer the question of which tags surrounds a given tag. Since we don't know it's place in the html hierarchy, we can't say if it is inside a `<pre>` tag or not. 

The solution is to for each tag, record which ancestors or path it has in the tree. For example, say you have the following html:

```html
<div>
  <p>
    <span>
      hi
    </span>
    foo
  </p>
</div>
```
Then each tag (opening, closing and text element) would have the following paths:

    <div>     (empty path)
    <p>       div
    <span>    div->p
    hi        div->p->span
    </span>   div->p
    foo       div->p
    </p>      div
    </div>    (empty path)

### Reducing

The needed algorithm can be implemented by a word with this signature:

```factor
: process-tag ( path tag -- tagpath next-path )
```
The idea is that the word takes a tag to process and the _current_ path and outputs the tags path and the _next_ path to be used by the next tag.


    

