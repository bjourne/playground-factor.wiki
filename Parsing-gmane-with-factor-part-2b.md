_Part 2b of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial._

In [part 2a](Parsing-gmane-with-factor-part-2a) we discussed one issue which complicates HTML rendering. Namely that the newline character does not break lines unless it appears within a `pre` tag.

## Reflowing Text

A different, but related problem is reflowing long paragraphs of text. Well-written HTML doesn't include explicit line breaks (`br` tags) and instead rely on the renderer to reflow the text into the element's allocated space. Since there are no explicit line breaks, the text can fill the available space regardless of font and character size.

Most terminals doesn't have the ability to reflow text which makes long lines look like this:

```factor
IN: scratchpad 50 [ 10 random random-ascii ] replicate " " join print
lfjfej ijen xpojsh rlnfy bmefvcwnk vxc pl udwuvhuh i mhsm mwjlu gpzpkxhrc hkgddfny zups zjkcki gcqhob h tnwdqu tyh ahnyykv huf powchebc as fhkxxz twktqtnlf hbp ds vofx xwoz tihcsgoys  tpll ebfkqpmig sxzayj zyjsn yrjtce mp jrgzdirsi phhokacf dwkiuir o g lfesqir erhge pl ain ffiyajl edwiuja bl
```

Just as we needed to explicitly handle newline characters, we need to
explicitly insert line breaks to make the text look as good as
possible.

## Quoting
