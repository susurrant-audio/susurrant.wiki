![Analysis Pipeline](https://gist.github.com/chrisjr/bdd71c718909cf2493f5/raw/1da1bcdf8886cd35b1f0c0c57093ce90b33bb6a8/pipeline.png)

The program takes in audio, textual, and social network data, drawn in this case from SoundCloud, and begins by extracting a set of audio features for analysis. The first feature, called gammatone-frequency cepstral coefficients (GFCCs), captures timbre similarly to the [mel-frequency cepstrum](http://en.wikipedia.org/wiki/Mel-frequency_cepstrum) with a slightly different psychoacoustic mapping; chroma and beat spectra represent harmony and rhythm respectively.

Vector quantization turns these continuous features into discrete labels, which can then be used as an input to topic modeling. The program feeds textual comments, tags, and audio features into the topic model, and then produces a visualization/sonification of the result.
