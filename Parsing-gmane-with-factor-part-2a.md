_Part 2a of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial._

Factor's HTML parsing vocab exists at [`html.parser`](http://docs.factorcode.org/content/vocab-html.parser.html)`. Here is a minimal usage example:

```factor
IN: scratchpad USE: html.parser
IN: scratchpad "<div>Hello!</div>" parse-html .
V{
    T{ tag { name "div" } { attributes H{ } } }
    T{ tag { name text } { text "Hello!" } }
    T{ tag { name "div" } { attributes H{ } } { closing? t } }
}
```