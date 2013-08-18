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
IN: scratchpad "<div>Hello <b>World!</b></div>" parse-html [ text>> dup "" ? ] map concat .
"Hello World!"
```