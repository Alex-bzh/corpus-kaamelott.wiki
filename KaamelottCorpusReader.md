The KaamelottCorpusReader class is based on the NLTK CorpusReader API to manipulate easy the corpus.

Load the class:
```py
>>> from KaamelottCorpusReader import KaamelottCorpusReader
```

Call a new instance:
```py
>>> kaam = KaamelottCorpusReader('./tagged', r'.*\.pos')
```

Get the identifiers of all the screenplays:
```py
>>> kaam.fileids()
['S01E01-heat.pos', 'S01E02-la-tarte-aux-myrtilles.pos', 'S01E03-la-table-de-breccan.pos', …]
```

Display a screenplay in raw format:
```py
>>> kaam.raw('S03E10-l-ankou.pos')
'Demetra\tIl y a quelque chose qui va pas ?\nDemetra\tIl était même pas vi…'
```

Display a list of words:
```py
>>> kaam.words('S03E10-l-ankou.pos')
['Il', 'y', 'a', 'quelque', 'chose', 'qui', 'va', 'pas', …]
```

Display a list of sents:
```py
kaam.sents('S03E10-l-ankou.pos')
```