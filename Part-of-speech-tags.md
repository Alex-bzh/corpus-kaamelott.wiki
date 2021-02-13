**Location:** `static/tagset_map.txt`

# Structure

Each tag used in the Kaamelott corpus finds its correspondence in different tagsets. The columns refer, in order, to the following tagsets:

1. the FTB tagset (see below)
2. the [French TreeTagger tagset]()
3. the [FrMG tagset](http://alpage.inria.fr/frmgwiki/content/tagset-frmg)
4. the [Universal tagset](http://www.lrec-conf.org/proceedings/lrec2012/pdf/274_Paper.pdf)

Some arbitrations have proved to be necessary:
- `X` tag, which is part of the Universal tagset but is absent from TreeTagger and FrMG tagsets, has been applied to map two categories:
  - `ET`
  - `PREF`
- As the TreeTagger tagset does not include a general `VER` tag to identify conjugated verbs, the `V` tag has been map with `VER:pres` (present tense) by default. This choice is justified by the fact that most of the cues in the screenplays use the present tense.
- A similar choice was made to identify verbs in the subjunctive. In the FTB tagset, both imperfect and subjunctive present are tagged with `VS`. As they cannot be dissociated, we have chosen to pair them with the `VER:subp` (subjunctive present).

# Example

```txt
CC	KON	coo	CCONJ
CLO	PRO:PER	cla	PRON
CLR	PRO:PER	clr	PRON
```

Consider the following sentence:

```txt
Je/CLS vous/CLO demande/V quand/CS même/ADV pas/ADV de/P manger/VINF des/DET briques/NC ./PONCT
```

Thanks to the tagset map, we should pair the object clitic pronoun (CLO) *vous* with the `PRO:PER`tag in a TreeTagger context.

# POS tags

The tags that identify the lexical category of a word-form are herited from the [*French Treebank*](http://ftb.llf-paris.fr):
- `ADJ` (adjective)
- `ADJWH` (WH-word adjective)
- `ADV` (adverb)
- `ADVWH` (WH-word adverb)
- `CC` (coordinating conjunction)
- `CLO` (object clitic pronoun)
- `CLR` (reflexive clitic pronoun)
- `CLS` (subject clitic pronoun)
- `CS` (subordinating conjunction)
- `DET` (determiner)
- `DETWH` (WH-word determiner)
- `ET` (foreign word)
- `I` (interjection)
- `NC` (common noun)
- `NPP` (proper noun)
- `P` (preposition)
- `P+D` (complex preposition/determiner)
- `P+PRO` (complex pronoun)
- `PONCT` (punctuation mark)
- `PREF` (prefix)
- `PRO` (strong pronoun)
- `PROREL` (relative pronoun)
- `PROWH` (WH-word pronoun)
- `V` (verb)
- `VIMP` (imperative tense)
- `VINF` (infinitive)
- `VPP` (past participle)
- `VPR` (present participle)
- `VS` (subjunctive)

To know more about the choices made, please read the [FTB documentation](http://ftb.llf-paris.fr/fichiers/public/guide-morphosynt.pdf).

# Credits

Abeillé, Anne, Clément, L., Toussenel, F. – "Building a treebank for French". In Abeillé, Anne (ed.) *Treebanks*. – Dordrecht : Kluwer, 2003. – p. 165-187.