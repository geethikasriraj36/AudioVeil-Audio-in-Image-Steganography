# AudioVeil – Audio in Image Steganography

A MATLAB-based project that demonstrates how digital audio can be hidden inside an image using **Least Significant Bit (LSB) steganography** and extracted during decoding.

## 📌 Project Overview

AudioVeil implements audio-in-image steganography, a data-hiding technique in which an audio signal is embedded into a digital image without producing noticeable changes to its visual appearance.

The project uses the Least Significant Bit (LSB) substitution technique to embed audio data into image pixel values. The resulting stego-image can then be used to recover the hidden audio through a reverse decoding process.

## 🎯 Objectives

- Hide an audio signal inside a digital cover image.
- Implement LSB-based audio embedding using MATLAB.
- Extract the hidden audio from the generated stego-image.
- Preserve the visual appearance of the original image.
- Demonstrate the application of steganography in multimedia information hiding.

## ⚙️ Technologies Used

- **MATLAB** – Implementation environment
- **Image Processing** – Reading, manipulating and saving digital images
- **Audio Processing** – Reading and reconstructing audio signals
- **LSB Substitution** – Audio data embedding and extraction

## 🔍 Methodology

### 1. Capacity Checking
Check whether the selected cover image has sufficient pixel capacity to accommodate the audio data.

### 2. Audio Encoding
- Read the input audio file.
- Convert audio samples into an 8-bit binary stream.
- Flatten the cover image into a pixel-value vector.
- Replace the least significant bits of image values with audio bits.
- Reshape and save the modified image as `stego.png`.

### 3. Audio Decoding
- Read the generated stego-image.
- Extract the least significant bits.
- Reconstruct the binary data into audio samples.
- Convert the reconstructed samples into an audio signal.
- Save the extracted audio as a WAV file.

## 📂 Repository Structure

```text
audio-in-image-steganography/
│
├── Audio_fits_img_check.mlx
├── Audioinimage_encoding_code.mlx
├── Audiodecoding_code.mlx
├── cover.png
├── stego.png
└── README.md
```

## 🚀 How to Run

1. Install MATLAB.
2. Clone or download this repository.
3. Open the project folder in MATLAB.
4. Open `Audio_fits_img_check.mlx` to check image and audio capacity.
5. Open `Audioinimage_encoding_code.mlx` and execute the encoding process.
6. Verify that the generated `stego.png` is saved.
7. Open `Audiodecoding_code.mlx` and execute the decoding process.
8. Listen to the recovered audio file.

**Note:** Ensure that the required input audio file and cover image are available at the paths specified in the MATLAB scripts. Update file paths if necessary.

## 📊 Expected Results

- A stego-image containing hidden audio information.
- Minimal visible difference between the original cover image and the stego-image.
- An extracted audio file generated during decoding.

## 🔐 Applications

- Confidential multimedia communication
- Digital information hiding
- Privacy-oriented data transmission
- Digital watermarking research
- Information security demonstrations

## ⚠️ Limitations

- LSB steganography is sensitive to image compression, resizing and editing.
- The amount of audio data that can be embedded depends on image capacity.
- Basic LSB substitution does not provide encryption.
- Additional security mechanisms would be needed for stronger protection.

## 🔮 Future Enhancements

- Encrypt audio before embedding.
- Implement random pixel selection.
- Explore DCT and DWT transform-domain techniques.
- Improve payload capacity and robustness.
- Investigate machine-learning-based adaptive embedding.

## 👩‍💻 Project Contributors

- Pavna Preethikha M
- Geethika Sriraj

## 📚 References

1. Johnson, N. F., & Jajodia, S. (1998). *Exploring Steganography: Seeing the Unseen*. IEEE Computer.
2. Provos, N., & Honeyman, P. (2003). *Hide and Seek: An Introduction to Steganography*. IEEE Security & Privacy.
3. Petitcolas, F. A. P., Anderson, R. J., & Kuhn, M. G. (1999). *Information Hiding — A Survey*. Proceedings of the IEEE.
4. Chan, C. K., & Cheng, L. M. (2004). *Hiding Data in Images by Simple LSB Substitution*. Pattern Recognition.

---

**Project:** AudioVeil – Audio in Image Steganography  
**Platform:** MATLAB  
**Technique:** Least Significant Bit (LSB) Substitution
