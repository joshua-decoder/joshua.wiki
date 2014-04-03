##### Step 0: Install Joshua
 

##### Step 1: Corpus Preparation

* Tokenize: 

```
cat <INFILE> | $JOSHUA/scripts/training/normalize-punctuation.pl en  
cat <INFILE> | $JOSHUA/scripts/training/penn-treebank-tokenizer.perl -l en 
```

* Trim (filter out sentences that are too long)

```
paste <INFILELIST> | $JOSHUA/scripts/training/trim_parallel_corpus.pl $maxlen |
$JOSHUA/scripts/training/split2files.pl <OUTFILELIST>
```

* Lowercase:

```
cat <INFILE> | $JOSHUA/scripts/lowercase.perl
```

##### Language Model Training
