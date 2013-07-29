_Part 2 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial._

If you are a heavy user of email, you know that mail come in different formats. Some are just plain text, others include fancy colored fonts and even images. The email protocols are incredibly lenient and doesn't impose any conditions on the payload of the message. For example, no one can say that "you're doing it wrong" if you as the payload send the base64-encoded string of a word document. However, even if your mail client supports opening base64-encoded word documents, most others don't and will therefore just see gibberish and won't be able to read your message. 

Convention is the only thing that separates a readable email message from an unreadable one. Methods for decoding the content of mails sent in the _de facto_ standardized formats have been built into most mail readers so people expect those formats to be safe to use. 

Over time, two formats have become dominant: html formatted and plain text formatted emails. Therefore we need to parse those two formats to display the email that Gmane archives in a good looking way. Plain text can be displayed almost verbatim, but html requires some more tricky parsing to render due to the tags. By the way, in this context I'm using the word render as "show in a tasteful way on some kind of output device." The output device is a text console, and tasteful is what my eyes thinks look good.

## What Exactly Should the Parser Do?
Well, consider this html page: http://article.gmane.org/gmane.comp.lang.factor.general/3334. 

