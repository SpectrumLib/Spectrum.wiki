This page provides short specifications for the two audio formats used by Prism and Spectrum for working with audio data. These are custom formats that are easily and efficiently written in pure managed code, and are designed to be fast at loading and processing, instead of strictly space efficient. This choice is due to speed being more important to most application/game developers, rather than distribution size.

*Note: These encodings were thought up and developed pretty independently (mostly as a personal-interest project), and so they are not modeled after existing encodings. That being said, these encoding ideas don't **feel** particularly novel, so if they seem similar to other encodings, the similarities are purely coincidental. I don't claim to have invented these encoding systems, if they already exist elsewhere.*

### Shared Header

In the context of audio files processed with Spectrum, both encodings share the same short header:

| Name | Offset | Size | Description |
|:-----------:|:------:|:----:|-------------------------------------------------------------------------------------------------------------------------|
| Frame Count | 0 | 4 | The `u32` number of sample frames (a frame is the collection of samples across all channels for a single sample point). |
| Sample Rate | 4 | 4 | The `u32` sample rate of the data, in Hz. |
| Stereo Flag | 8 | 1 | A `u8` value representing if the data is stereo (1 = true, 0 = false). |
| Encoding | 9 | 1 | A `u8` value representing the encoding used on the data (0 = RLAD). |

This header is for Prism content files only. The encoding specifications only describe the audio data format, not any sort of header/metadata/frame format that goes along with the audio data.

## RLAD (Run-Length Accumulating Deltas)

Encoder: [RLADAudio.cs](https://github.com/SpectrumLib/Spectrum/blob/master/Prism.Pipeline/Builtin/Audio/FSRAudio.cs)

Decoder: [RLADStream.cs](https://github.com/SpectrumLib/Spectrum/blob/master/Spectrum/Audio/RLADStream.cs)

RLAD is the lossless audio compression algorithm used by Prism and Spectrum. RLAD works by encoding runs of audio samples as the differences (deltas) between the real sample, and the running sum of all of the differences that came before the sample. The audio data is split into "chunks" of data that are 8 frames long (8 samples in mono, 16 samples in stereo), and the smallest possible of three delta sizes is chosen so that all of the deltas in the chunk can be encoded with no loss of data. Adjacent chunks of the same size type are then combined into larger chunks of up to 512 frames each. In the output data, each chunk header takes up a single byte, and is followed by the packed deltas.

The size types for the chunks are:
1. `Small` - The deltas are all between [-127, 127], and are encoded in 8 bits each.
2. `Medium` - The deltas are all between [-2047, 2047], and are encoded in 12 bits each.
3. `Full` - The deltas are all greater than 2047, and so the chunk is encoded as full 16-bit samples, instead of deltas.

Each chunk header is 1 byte, with the 2 most significant bits giving the `size type`, and the 6 least significant bits giving the number of `extra` 8-frame chunks that are in the full chunk. This encoding allows 4 size types (0 = small, 1 = medium, 2 = full, 3 = unused), and up to 64 chunks (512 frames). Because 6 bits encodes the numbers [0, 63], the formula for calculating the number of frames is `(extra + 1) * 8`.

All samples/deltas are tightly packed at their relative sizes (8, 12, or 16 bits) as signed 2s complement integers. Stereo data is interleaved.

Testing was done with a variety of songs of difference genres, and human speech, and in most cases achieved a 20-30% reduction in file size (70-80% of the original size). It is possible to engineer audio data that will actually become larger with this algorithm, but all standard audio files should see smaller sizes.

## FSR (Fractional Slope Residuals)

FSR is the old lossy algorithm used by Prism and Spectrum. It achieved a 40% reduction in file size, but produced noticeable artifacts for high-frequency noise. It is being reworked before being included again.