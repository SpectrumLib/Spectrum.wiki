This page provides short specifications for the two audio formats used by Prism and Spectrum for working with audio data. These are custom formats that are easily and efficiently written in pure managed code, and are designed to be fast at loading and processing, instead of strictly space efficient. This choice is due to speed being more important to most application/game developers, rather than distribution size.

*Note: These encodings were thought up and developed pretty independently (mostly as a personal-interest project), and so they are not modeled after existing encodings. That being said, these encoding ideas don't **feel** particularly novel, so if they seem similar to other encodings, the similarities are purely coincidental. I don't claim to have invented these encoding systems, if they already exist elsewhere.*

### Shared Header

In the context of audio files processed with Spectrum, both encodings share the same short header:

| Name | Offset | Size | Description |
|:-----------:|:------:|:----:|-------------------------------------------------------------------------------------------------------------------------|
| Frame Count | 0 | 4 | The `u32` number of sample frames (a frame is the collection of samples across all channels for a single sample point). |
| Sample Rate | 4 | 4 | The `u32` sample rate of the data, in Hz. |
| Stereo Flag | 8 | 1 | A `u8` value representing if the data is stereo (1 = true, 0 = false). |
| Lossy Flag | 9 | 1 | A `u8` value representing the encoding used on the data (1 = S3R, 0 = RLAD). |

This header is for Prism content files only. The encoding specifications only describe the audio data format, not any sort of header/metadata/frame format that goes along with the audio data.

## FSR (Fractional Slope Residuals)

Encoder: [FSRAudio.cs](https://github.com/SpectrumLib/Spectrum/blob/master/Prism.Pipeline/Builtin/Audio/FSRAudio.cs)

Decoder: ***TODO***

This format is a fixed length compression format, and will always reduce the size of the audio to 62.5% of its original size (it encodes 8 bytes of audio data into 5 bytes only). It provides a very fast way to achieve a not inconsequential compression ratio, both encoding and decoding at HDD-limited speeds.

The audio data is split up into "chunks" of 4 samples (or 8 interleaved samples, for stereo data). The first sample of a chunk is encoded in the full 16-bit signed integer format, and the remaining three samples are encoded in what I've come to call "fractional slope residuals". These are fixed-point normalized numbers that represent a certain fractional step of the difference between the full sample of the current chunk, and the full sample of the next chunk (the "slope"). These are encoded in 8-bits each, with the first bit as a sign bit, and the last 7 bits as an unsigned integer between 0 and 127, inclusive. The three samples are encoded as a certain number of these steps away from the middle value between the two border values used to calculate the slope.

An attempt at a diagram:

![FSR Encoding](https://github.com/SpectrumLib/Spectrum/blob/master/Resources/Wiki/FSRChunk.png)

Algorithm in psudo-code (written assuming Mono audio, but Stereo is identical with added interleaving):

```
Input: Stream of 16-bit signed integer samples of size 4*N + 1 samples.

Output: Stream of 5-bit chunks, each with one 16-bit full sample, and three 8-bit encoded samples.

Steps (for each chunk of 4 samples):
  1.   set SLOPE := diff of border samples (sample 1 of this chunk, and sample 1 of next chunk)
  2.   set STEP := Floor[Max[Abs[SLOPE / 127], 1]]
  3.   set MID := Floor[Mean[left border sample, right border sample]]
  4.   Write the left border sample to the output stream as a little-endian 16-bit signed integer
  5.   For each intermediate sample S_i in i=1,2,3:
  6.       set DIFF := Abs[MID - S_i]
  7.       set SDIFF := Clamp[Floor[DIFF / STEP], 0, 127]   (DIFF in terms of STEP, absolute value, in first 7-bits)
  8.       If DIFF < 0:
  9.           set SDIFF := SDIFF | 0x80    (set the highest bit to 1 to signify a negative difference)
  10.      Write SDIFF to the output stream as an 8-bit unsigned integer
```