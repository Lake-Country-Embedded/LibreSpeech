# LibriSpeech dev-clean mirror

Unmodified copy of the `dev-clean` subset of the LibriSpeech ASR corpus:
5.4 hours of read English speech from 40 speakers (20 female, 20 male),
2703 utterances as 16 kHz mono FLAC with reference transcripts.

- Source: https://www.openslr.org/12 (`dev-clean.tar.gz`,
  md5 `42e2234ba48799c1f50f24a7926300a1`)
- Corpus documentation: [README.TXT](README.TXT)
- Speaker metadata (sex, minutes, name): [SPEAKERS.TXT](SPEAKERS.TXT)

## Layout

```
dev-clean/<speaker>/<chapter>/<speaker>-<chapter>-<utterance>.flac
dev-clean/<speaker>/<chapter>/<speaker>-<chapter>.trans.txt
```

## License

LibriSpeech (c) 2014 by Vassil Panayotov, licensed under the
[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).
See [LICENSE.TXT](LICENSE.TXT). The audio is derived from public domain
LibriVox recordings.

Citation:

> V. Panayotov, G. Chen, D. Povey and S. Khudanpur, "Librispeech: an ASR
> corpus based on public domain audio books," ICASSP 2015.
