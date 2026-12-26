# minbpe-blood: a minbpe CLI port in Blood for byte-pair encoding tokenization

minbpe-blood is a command-line byte-pair encoding tokenizer for language models, written in [Blood](https://github.com/anomalyco/blood) as a port of [minbpe](https://github.com/karpathy/minbpe) (commit 1acefe8). It is for running minbpe training, encoding, and decoding from the shell with the same merges, token ids, `.model` and `.vocab` files, and error messages. This is an independent port, not made or endorsed by the minbpe project. Blood is pre-alpha (built with 0.0.23), and so is this tool.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

With Blood 0.0.23, in this folder:

```sh
blood build minbpe.main -o minbpe-blood
blood test
```

## Use

minbpe is a Python library with one script, `train.py`. Without a command this tool does what that script does. The
other commands are the methods of the library:

```sh
minbpe-blood train -o my -n 1000 -s '<|endoftext|>=100257' text.txt    # writes my.model and my.vocab
minbpe-blood encode -m my.model -a all text.txt > ids.txt              # [104, 262, ...]
minbpe-blood decode -m my.model ids.txt
minbpe-blood save -m my.model -o copy                                  # load() and save()
minbpe-blood encode -t gpt4 --ranks cl100k_base.tiktoken text.txt      # GPT4Tokenizer
minbpe-blood save-vocab --ranks cl100k_base.tiktoken -o gpt4.vocab
```

`-t basic` is `BasicTokenizer`; the default is `RegexTokenizer`. `minbpe-blood --help` lists all options. Without a
file they read standard input. Exit code: 0, 1 for a failure (with the last line of Python's message), 2 for a wrong
command line.

As in minbpe, a model keeps its split pattern but loading it does not use that pattern: give `-p` again to `encode`.
Special tokens in a text make `encode` fail unless you say what to do with them (`-a all`, `-a none`, `--allow`).

## Missing or different

- The GPT-4 vocabulary is not downloaded. minbpe gets it through the package tiktoken. This tool reads the file that
  tiktoken keeps in its cache, or the one you name with `--ranks`, and otherwise says where to get it.
- **Not checked with the real GPT-4 vocabulary**, only with made-up ones of the same form.
- It cannot be imported as a Python library.
- Your own patterns (`-p`) run on Blood's `regex` package. `\w`, `\d`, `\b`, `\s` and general categories such as `\p{L}`
  are as in Python's `regex`. Scripts, long names (`\p{Letter}`), `\p{Emoji}`, `[[:alpha:]]`, `\X`, some letters under
  `(?i)`, and syntax only Python has (fuzzy matching, recursion) can differ or be refused, with other error texts.
  The patterns of GPT-2 and GPT-4 have their own code and are not affected.
- Numbers in a model file must fit in 64 bits and use the digits 0 to 9. A text can have up to 4 GB.
- Only tested on macOS on Apple silicon.

## Checked against minbpe

With Python 3.15.2 and `regex` 2026.12.23:

- `train.py`: the same output (except the time) and the same four files.
- About 30,000 comparisons on random texts, 25 patterns, special tokens and damaged model files: training output, files,
  token ids, decoded text and error messages are all the same.
- The two built-in patterns and the `.vocab` escapes at every place where the Unicode data changes.
- minbpe's own tests, run against this tool: 16 of 21 pass. The other 5 compare with tiktoken, which was not installed.

## Measured

Apple silicon Mac, while the machine was busy, so the times are approximate. Time and peak memory, one run each (start-up:
three runs). 0.2 MB is minbpe's own test text; 0.9 MB is that five times; 13 MB is random words from it.

| | minbpe | minbpe-blood |
|---|---|---|
| Start-up: encode 3 bytes | 0.03 to 0.05 s, 25 MB | under 0.01 s, 2.4 MB |
| Train basic, 512 tokens, 0.2 MB | 4.7 s, 35 MB | under 0.01 s, 7 MB |
| Train regex, 512 tokens, 0.2 MB | 14.9 s, 39 MB | 0.01 s, 5 MB |
| Train basic, 258 tokens, 13 MB | 7.4 s, 405 MB | 0.2 s, 176 MB |
| Train regex, 258 tokens, 13 MB | 12 s, 1058 MB | 0.1 s, 18 MB |
| Encode basic, 0.9 MB | 41 s, 344 MB | 0.04 s, 3.5 MB |
| Encode regex, 0.9 MB | 2.2 s, 39 MB | 0.03 s, 3.5 MB |
| Decode regex, 0.9 MB | 0.16 s, 76 MB | 0.04 s, 4.7 MB |

Training a basic tokenizer with 20,000 tokens on the 13 MB takes about 370 MB here. minbpe was not measured on that,
as it would take hours.

## Questions

### Can minbpe-blood replace minbpe in Python workflows?

No, it is a pre-alpha command-line program built on pre-alpha Blood 0.0.23 and cannot be imported as a Python library. It also does not download the GPT-4 vocabulary automatically, has not been checked against the real GPT-4 vocabulary, and is only tested on macOS on Apple silicon. Custom `-p` regex patterns use Blood's `regex` package and can differ from Python's `regex` on scripts, long property names, `\p{Emoji}`, fuzzy matching, or recursion, and texts are limited to 4 GB.

### How fast is minbpe-blood compared to minbpe?

In approximate single-run timings measured by this project on an Apple silicon Mac, training a 512-token regex tokenizer on 0.2 MB took 0.01 s and 5 MB of peak memory versus 14.9 s and 39 MB for minbpe. Encoding 0.9 MB took 0.04 s and 3.5 MB for basic versus 41 s and 344 MB, and 0.03 s and 3.5 MB for regex versus 2.2 s and 39 MB. Decoding 0.9 MB with regex took 0.04 s and 4.7 MB versus 0.16 s and 76 MB.

### Does minbpe-blood produce the same tokenizer files as minbpe?

In about 30,000 comparisons run by this project against minbpe across random texts, 25 patterns, special tokens, and damaged model files, training output, `.model` and `.vocab` files, token ids, decoded text, and error messages matched. Of minbpe's 21 own tests, 16 pass and the other 5 were not run because they compare against tiktoken, which was not installed.

## Licence

MIT, see `LICENSE`. The method, patterns, file format and messages come from
[minbpe](https://github.com/karpathy/minbpe), Copyright (c) 2024 Andrej. `tables.blood` holds data from the Unicode
Character Database, see `LICENSE-UNICODE`.
