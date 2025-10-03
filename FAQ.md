## What the disadvantages/advantages of the different dictionaries are?

> - From [issue comment @ issue #277](https://github.com/ikawaha/kagome/issues/277#issuecomment-1398692460)

Dictionaries in `kagome` are a "set of morphemes" of [dict.Dict](https://pkg.go.dev/github.com/ikawaha/kagome-dict/dict#Dict) type, and the differences are the information contained in the dictionary.

IPADIC has a vocabulary of about 400,000 words and UniDIC about 750,000; **IPADIC is suitable for memory-limited environments and most use cases**, while **UniDIC is more suitable for splitting words when searching** by its shorter lexical units.

This means that `UniDIC` is more efficient than `IPADIC` if the main purpose is to use the `Wakachi()` function.

For more pros and cons of the dictionaries, see "[About the dictionary](https://github.com/ikawaha/kagome/wiki/About-the-dictionary)" | kagome | Wiki @ GitHub

## What is the difference between `Tokenizer.Analyze()` and `Tokenizer.Tokenize()`?

> - From [issue #293](https://github.com/ikawaha/kagome/issues/293#issuecomment-1297255056)

Simply `t.Tokenize(s)` is an alias of `t.Analyze(s, tokenizer.Normal)`.

The argument "`tokenizer.Normal`" describes the [segmentation modes](https://github.com/ikawaha/kagome?tab=readme-ov-file#segmentation-modes) (splitting strategies) during analysis.

`kagome` has some segmentation mode.

- **Normal:** Regular segmentation
- **Search:** Use a heuristic to do additional segmentation useful for search
- **Extended:** Similar to search mode, but also uni-gram unknown words

## What is the difference between `Tokenizer.Wakati()` and `Tokenizer.Tokenize()`?

> - From [issue #274](https://github.com/ikawaha/kagome/issues/274#issuecomment-1195519237)

`Wakati()` gives you just the words, while `Tokenize()` gives the words plus full linguistic details like part-of-speech.

As you may know, most Asian texts are not word-separated. The word "`wakati`" means "[word divide](https://en.wikipedia.org/wiki/Word_divider
)" in Japanese. Thus, `wakati` helps to divide the text into word tokens. Imagine the following.

- `Wakati("thistextwritingissomewhatsimilartotheasianstyle.")` --> `this text writing is somewhat similar to the asian style.`

The `Tokenizer.Wakati()` is used to simply divide the text into space-separated-words. Used to create a meta data for a Full-text search. E.g. [FTS5](https://www.sqlite.org/fts5.html) in SQLite3.

The `Tokenizer.Tokenize()` is similar to `Wakati()`. But each `wakatized`(?) chunks contains more information. Mostly used to analyze the grammar, text-lint and etc.

## What are the pros/cons of using the different dictionaries?

> - From [issue #274](https://github.com/ikawaha/kagome/issues/274#issuecomment-1195519237)

In order to do the `wakati` thing, a word dictionary is needed to determine the proper names, nouns, etc. of a word.

The difference between dictionaries is simply the number of words. The default built-in dictionary supports most of the important proper names, nouns, verbs, etc.

**The "pros"** of using different dictionaries is, therefore, that they can separate words more accurately. Imagine the following.

- `Mr.McIntoshandMr.McNamara` --> `Mr. Mc Into sh and Mr. Mc Namara` or `Mr. McIntosh and Mr. McNamara`

And **the "cons"** would be memory usage and slowness.

