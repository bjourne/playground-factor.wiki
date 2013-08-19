_Part 2b of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial._

In [part 2a](Parsing-gmane-with-factor-part-2a) we discussed one issue which complicates HTML rendering. Namely that the newline character does not break lines unless it appears within a `pre` tag.

## Reflowing Text

A different, but related problem is reflowing long paragraphs of text. Well-written HTML doesn't include explicit line breaks (i.e `br` tags) and instead rely on the renderer to reflow the text into the element's allocated space. Since there are no explicit line breaks, the text can fill the available space regardless of font and character size.

Most terminals doesn't have the ability to reflow text which makes long lines look like this:

```factor
IN: scratchpad 50 [ 10 random random-ascii ] replicate " " join print
lfjfej ijen xpojsh rlnfy bmefvcwnk vxc pl udwuvhuh i mhsm mwjlu gpzpkxhrc hkgddfny zups zjkcki gcqhob h tnwdqu tyh ahnyykv huf powchebc as fhkxxz twktqtnlf hbp ds vofx xwoz tihcsgoys  tpll ebfkqpmig sxzayj zyjsn yrjtce mp jrgzdirsi phhokacf dwkiuir o g lfesqir erhge pl ain ffiyajl edwiuja bl
```

Just as we needed to explicitly handle newline characters, we need to
explicitly insert line breaks to make the text look as good as
possible.

## Quoting

Similarily, quoting in HTML is done with the `blockquote` tag, but we will instead convert that to the "old-school" plain text style of prefixing each line with a number of > characters equal to the nesting depth of the text. Both quoting and line-breaking paragraphs are implemented in this micro (only 11 code lines) vocabulary:

```factor
USING: fry kernel sequences splitting unicode.categories wrap.strings ;
IN: gmane.html2text.paragraphs

CONSTANT: line-width   78
CONSTANT: quote-string " > "

: string-prefix ( quote-level str -- prefix )
    [ blank? not ] split1-when drop
    [ [ quote-string ] replicate concat ] dip append ;

: wrap-string2 ( string width indent -- newstring )
    [ wrap-indented-string ] [ '[ _ ] ] bi when-empty ;

: line>string ( quote-level str -- str' )
    [ string-prefix ] keep line-width rot wrap-string2 ;
```
The vocabulary name is nested three levels. So the code should be written in a file `paragraphs.factor` contained by the directory `paragraphs` in directory `html2text` in another directory `gmane`.

Suppose we have some paragraph with four levels of quoting, here is how it would look like formatted by `line>string`:

```factor
IN: scratchpad 4 50 [ 10 random random-ascii ] replicate " " join line>string print
 >  >  >  > q kkuvtagmq nlhcpys npsphbp ead znvnmsqz mjzx niarzmg oruuk
 >  >  >  > tdefilqys akw cppab mlifdne x wfblzn djuek zczlw wje zlqcifuj tjc
 >  >  >  > ryw nvt jc mlz ejletcgn yozu xny fgz hon eqgzu lhjct rktbgu dpcza
 >  >  >  > vzgdv fwisae hohwmp tcbmq q carq vl klqba kzkekkyj ezr
```

Also try this line which generates a random sequence of pairs of quote levels and paragraph strings and feeds it to `line>string`:

```factor
IN: scratchpad 3 [ 3 random 50 [ 10 random random-ascii ] replicate " " join 2array ] replicate [ first2 line>string ] map "\n\n" join print
 >  > zvuhgjutr qoqjgqke pkehnbljj w ziakcir ekgplszfs ubefjdv yscvzgkb gufqu
 >  > l ofcfsbyzp j qhwykmx b ytti arrxvfc vdz yosnagflw vpfxjdx cjfgnmln
 >  > ierlyzj zjllclxsq nwaowza zrpapc pxmcmbd si jnp at nfqewb cteo zyospzy
 >  > cqbpceex wur qvhu oomd epg texh vzop nfoa ggsicbwvk lnttejtk dzy rzvtedm
 >  > mwbrfklbo ujiivsg

qtntukpbn mbkwvy cjua ibln xvhgsp qlyrnypf onqi u wb kbs fxprjlh spgz q bcpgk
qhops rfzrrtk a zgkevgiuz tghkgs vpexacrgk wjeopmqp tz gzwve xkdy cdqjxrml
howozjuyr qy tqkhz jbnv frosa cyey bdbbt v ykoynvd uwzj okjfpjqp gmilleyd
cqwkdj rxxv kxyvr xcckx wty xmwhp urzegule b

 > rzk cqboqdifn cdukupnij velgrwnen vyhaad nudgux vlh ggjqs mmo nas acmksa
 > ez yt olaunhnt lkfsdlzv nexuk bgfuondtj jct zx hlusy mtztvcece vftrp ydiqa
 > hnabmvmex hyyjm bwx z f eyizwf jeft gyctx jpkz mapl arx rqhq sfqhvk bkwsth
 > soona f l wnek jbio qeuh r kmvtofdcj
```

Looks almost like a real plain text email, doesn't it? Now all that is left is to parse the html source into a sequence of quote level and string pairs because all the other pieces of the puzzle are in place. Onwards to [part 2c](Parsing-gmane-with-factor-part-2c)!