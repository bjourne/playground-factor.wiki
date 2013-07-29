_Part 2 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial._

If you are a heavy user of email, you know that mail come in different formats. Some are just plain text, others include fancy colored fonts and even images. The email protocols are incredibly lenient and doesn't impose any conditions on the payload of the message. For example, no one can say that "you're doing it wrong" if you as the payload send the base64-encoded string of a word document. However, even if your mail client supports opening base64-encoded word documents, most others don't and will therefore just see gibberish and won't be able to read your message. 

Convention is the only thing that separates a readable email message from an unreadable one. Methods for decoding the content of mails sent in the _de facto_ standardized formats have been built into most mail readers so people expect those formats to be safe to use. 

Over time, two formats have become dominant: html formatted and plain text formatted mails. Those formats are what we will focus on and write a simple _renderer_ for. Most often renderers produce images as output, but this renderer will just produce a string that looks good when printed on a text console. 
