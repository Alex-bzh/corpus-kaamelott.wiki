The KaamelottCorpusReader class is based on the NLTK CorpusReader API to manipulate easy the corpus.

Load the class:
```py
import KaamelottCorpusReader
```

Call a new instance:
```py
kaam = KaamelottCorpusReader.KaamelottCorpusReader('./tagged', r'.*\.pos')
```

Get the identifiers of all the screenplays:
```py
kaam.fileids()
```

Display the screenplay in raw format:
```py
kaam.raw('S03E10-l-ankou.pos')
```

Display a list of words:
```py
kaam.words('S03E10-l-ankou.pos')
```

Display a list of sents:
```py
kaam.sents('S03E10-l-ankou.pos')
```