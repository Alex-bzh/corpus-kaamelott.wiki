The KaamelottCorpusReader class is based on the NLTK CorpusReader API to easily manipulate the corpus.

Load the class and call a new instance:
```py
from KaamelottCorpusReader import KaamelottCorpusReader

kaam = KaamelottCorpusReader('./tagged', r'.*\.pos')
```

Get the identifiers of all the screenplays:
```py
kaam.fileids()
# ['S01E01-heat.pos', 'S01E02-la-tarte-aux-myrtilles.pos', 'S01E03-la-table-de-breccan.pos', …]
```

Display a screenplay in raw format:
```py
kaam.raw('S01E01-heat.pos')
# Karadoc\tBon, je vais essayer de trouver un petit lièvre pour ce soir parce qu'il commence à faire faim !\nBohort\tJe me demande…
```

Display a list of words:
```py
kaam.words('S01E01-heat.poss')
# ['Bon', ',', 'je', 'vais', 'essayer', 'de', 'trouver', 'un', 'petit', 'lièvre', …]
```

Display a list of sents:
```py
kaam.sents('S01E01-heat.pos')
# ["Bon, je vais essayer de trouver un petit lièvre pour ce soir parce qu'il commence à faire faim !", 'Je me demande…', …]
```

Display a screenplay in tagged format (the speakers are preserved):
```py
tagged = kaam.tagged_corpus('S01E01-heat.pos')

for cues in tagged.values():
    print(cues)
# [('Karadoc', [[('Bon', 'ADJ', 'bon'), (',', 'PONCT', ','), ('je', 'CLS', 'il'), ('vais', 'V', 'aller'),…]]), …]
```

Display the list of words in a screenplay, along with their tags:
```py
kaam.tagged_words('S01E01-heat.pos')
# [('Bon', 'ADJ', 'bon'), (',', 'PONCT', ','), ('je', 'CLS', 'il'), ('vais', 'V', 'aller'), ('essayer', 'VINF', 'essayer'), …]
```

Display the list of tagged sents in a screenplay:
```py
kaam.tagged_sents('S01E01-heat.pos')
# [[('Bon', 'ADJ', 'bon'), (',', 'PONCT', ','), ('je', 'CLS', 'il'), ('vais', 'V', 'aller'), …], …]
```