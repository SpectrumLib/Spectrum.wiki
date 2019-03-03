This page provides short specifications for the two audio formats used by Prism and Spectrum for working with audio data. These are custom formats that are easily and efficiently written in pure managed code, and are designed to be fast at loading and processing, instead of strictly space efficient. This choice is due to speed being more important to most application/game developers, rather than distribution size.

*Note: These encodings were thought up and developed pretty independently (mostly as a personal-interest project), and so they are not modeled after existing encodings. That being said, these encoding ideas don't feel particularly novel, so if they seem similar to other encodings, the similarities are purely coincidental. I don't claim to have invented these encoding systems, if they already exist elsewhere.*

### Shared Header

In the context of audio files processed with Spectrum, both encodings share the same short header:

| Name | Offset | Size | Description |
|:-----------:|:------:|:----:|-------------------------------------------------------------------------------------------------------------------------|
| Frame Count | 0 | 4 | The `u32` number of sample frames (a frame is the collection of samples across all channels for a single sample point). |
| Sample Rate | 4 | 4 | The `u32` sample rate of the data, in Hz. |
| Stereo Flag | 8 | 1 | A `u8` value representing if the data is stereo (1 = true, 0 = false). |
| Lossy Flag | 9 | 1 | A `u8` value representing the encoding used on the data (1 = S3R, 0 = RLAD). |

This header is for Prism content files only. The encoding specifications only describe the audio data format, not any sort of header/metadata/frame format that goes along with the audio data.

## S3R (Simple Staggered Sample Residuals)

This is the lossy format. It works by providing a full 16-bit signed integer encoding for all even-numbered samples. Odd-numbered samples are instead encoded as an 8-bit signed integer giving the difference between the average of the two adjacent samples, and the real sample value. 

Because this is clipped in the range [-128, 127], rapidly changing audio waveforms will get clipped, which is where the algorithm becomes lossy. However, in testing, most audio files will only have <20% of samples actually clipped, and the amount that they are clipped by is often less than 2% of the total dynamic range.