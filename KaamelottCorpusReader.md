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
# Karadoc\tBon, je vais essayer de trouver un petit lièvre pour ce soir parce qu'il commence à faire faim !\nBohort\tJe me demande comment vous faites, moi je serais incapable de trouver de quoi manger dans la forêt.\n
```

Display a list of words:
```py
kaam.words('S03E10-l-ankou.pos')
# ['Il', 'y', 'a', 'quelque', 'chose', 'qui', 'va', 'pas', …]
```

Display a list of sents:
```py
kaam.sents('S03E10-l-ankou.pos')
# ['Il y a quelque chose qui va pas ?', 'Il était même pas vieux.', …]
```

Display a screenplay in tagged format (the speakers are preserved):
```py
tagged = kaam.tagged_corpus('S03E10-l-ankou.pos')

for cues in tagged.values():
    print(cues)
# [('Demetra', [[('Il', 'CLS'), ('y', 'CLO'), ('a', 'V'), ('quelque', 'DET'), ('chose', 'NC'),…]]), …]
```

Display the list of words in a screenplay, along with their tags:
```py
kaam.tagged_words('S03E10-l-ankou.pos')
# [('Il', 'CLS'), ('y', 'CLO'), ('a', 'V'), ('quelque', 'DET'), ('chose', 'NC'), ('qui', 'PROREL'), …]
```

Display the list of tagged sents in a screenplay:
```py
kaam.tagged_sents('S03E10-l-ankou.pos')
# [[('Il', 'CLS'), ('y', 'CLO'), ('a', 'V'), ('quelque', 'DET'), ('chose', 'NC'), ('qui', 'PROREL'), …], …]
```