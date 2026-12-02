
# 1. Introduction

Optical Character Recognition (OCR) is a technology that allows computers to extract written or printed text from images, scanned documents, and other visual sources. When a camera captures an image of a document, the computer initially stores it as pixels rather than editable text. OCR converts those visual patterns into machine-readable characters that can be searched, edited, translated, or processed by other applications.

OCR is widely used for document digitization, automated data entry, license plate recognition, and translation. It also plays an important role in assistive technology, allowing text captured from physical objects to be converted into speech for users with visual impairments or reading difficulties.

This article explains the main stages of an OCR pipeline, demonstrates how OpenCV and Tesseract can be combined to extract text from images, and examines common recognition challenges. It also discusses how OCR can be implemented on embedded systems such as the Raspberry Pi to support portable translation and assistive reading devices.

# 2. How Does OCR Work?

An OCR system generally performs several operations to convert an image into readable text. Although implementations differ, the process can be divided into four main stages: image preprocessing, text detection, character recognition, and postprocessing [1]. Figure 1 illustrates how these stages form a complete OCR pipeline.

<!-- Insert revised Figure 1 here -->

*Figure 1. General OCR pipeline showing image capture, preprocessing, text detection, character recognition, postprocessing, and extracted text.*

## 2.1 Image Preprocessing

Before recognizing text, an OCR system may preprocess an image to improve its readability. Camera images can contain shadows, uneven lighting, blurred characters, or background objects that interfere with recognition.

One common technique is grayscale conversion, which transforms a color image into a single channel representing pixel intensity. Since text recognition often relies on contrast between characters and their background, grayscale images can simplify subsequent processing.

Another technique is thresholding, which separates text from its background based on pixel intensity. In binary thresholding, pixels above a specified threshold are assigned one value, while pixels below it are assigned another. This can produce an image containing black text on a white background.

However, a single threshold may perform poorly when lighting varies across an image. Adaptive thresholding addresses this by calculating thresholds using neighboring pixels, making it useful when a document contains shadows or uneven illumination [2].

As shown in Figure 2, adaptive thresholding can preserve details that may be lost when a single global threshold is applied across an unevenly illuminated image.

<img width="446" height="416" alt="Comparison of image thresholding techniques" src="https://github.com/user-attachments/assets/6bfd00fe-3274-420b-99cf-4c6fb0c0cb88" />

*Figure 2. Comparison of an original grayscale image, global thresholding, adaptive mean thresholding, and adaptive Gaussian thresholding. Source: OpenCV documentation [2].*

Other preprocessing techniques include noise reduction, rotation correction, and perspective transformation. These operations can improve text visibility, although excessive preprocessing may remove useful character details.

## 2.2 Text Detection

After preprocessing, the OCR system must determine where text appears within the image. This process is called text detection or text localization.

Text detection identifies regions containing words, lines, or paragraphs while separating them from unrelated objects. Traditional techniques may analyze edges, connected components, and spacing to locate possible text regions. More advanced systems use machine learning models trained to identify text under different visual conditions.

For example, an image of a textbook page may contain paragraphs, diagrams, and mathematical equations. The OCR system must distinguish text regions from surrounding visual elements before attempting recognition.

Depending on the OCR engine, text detection may be performed automatically through internal page segmentation rather than requiring a separate external model [1].

## 2.3 Character Recognition

Once text regions have been identified, the OCR engine attempts to recognize the characters they contain.

Traditional OCR approaches include template matching and feature-based recognition. Template matching compares character shapes against stored patterns, while feature-based recognition examines distinguishing properties of characters. Earlier versions of Tesseract relied on character segmentation, feature extraction, and classification [1].

Modern OCR engines often use machine learning to recognize visual patterns. Tesseract 4 introduced a recognition engine based on Long Short-Term Memory (LSTM) neural networks [3].

An LSTM is a type of recurrent neural network designed to retain information across a sequence. Instead of requiring every character to be isolated before recognition, Tesseract's LSTM engine processes features extracted from a line of text as an ordered sequence. Information from surrounding positions helps the network determine which characters are most likely to appear.

For example, the lowercase letter "l", uppercase letter "I", and number "1" can look nearly identical in certain fonts. By considering surrounding characters, a sequence-based recognition system can better distinguish between visually similar symbols.

This approach is particularly useful when characters are closely spaced or difficult to separate individually. However, recognition accuracy still depends on the quality of the input image and the training data used by the model.

## 2.4 Postprocessing

OCR output may contain errors even after the recognition stage. Postprocessing attempts to improve the extracted text by correcting mistakes and restoring meaningful formatting.

One approach uses dictionaries or language-based processing to identify unlikely character sequences. For example, a recognition result of "he11o" could potentially be corrected to "hello" based on its surrounding context.

Postprocessing may also involve adjusting spaces, reconstructing paragraphs, or preserving the document's original layout.

The required processing depends on the application. A document scanner may prioritize retaining paragraph structure, while a translation device may prioritize extracting the correct sequence of words. Automatic corrections must also be applied carefully because unfamiliar names or technical terms may otherwise be incorrectly modified.

# 3. OCR Software Tools

Two commonly used tools for developing OCR applications are OpenCV and Tesseract OCR. They perform different functions but can be combined into a single processing pipeline.

## 3.1 OpenCV

OpenCV is an open-source computer vision library that provides tools for processing and analyzing images. Although it is not primarily an OCR engine, it includes functions that can prepare images for text recognition.

Developers can use OpenCV to perform grayscale conversion, noise reduction, thresholding, image cropping, and geometric transformations.

For example, when a camera captures a document under uneven lighting, OpenCV can apply adaptive thresholding before passing the image to a recognition engine [2].

## 3.2 Tesseract OCR

Tesseract is an open-source OCR engine that recognizes printed text from images and scanned documents. It supports numerous languages and can be integrated into applications using command-line tools or programming interfaces [3].

Tesseract also provides Page Segmentation Modes (PSMs) that control how the engine interprets the structure of an image [4].

| PSM | Assumed Text Layout |
| --- | --- |
| 3 | Automatic page segmentation |
| 6 | Single uniform block of text |
| 7 | Single line of text |
| 8 | Single word |
| 11 | Sparse text |

These settings are useful when the developer already knows the approximate layout of the text being captured. For example, a portable reading device designed to capture one highlighted line may benefit from PSM 7 rather than automatic full-page segmentation.

## 3.3 Combining OpenCV and Tesseract in Python

A basic OCR pipeline can be implemented using OpenCV for image preprocessing and the pytesseract Python wrapper for text recognition [5].

On a Debian-based Linux system, including Raspberry Pi OS, the required dependencies can be installed using:

```bash
sudo apt update
sudo apt install tesseract-ocr tesseract-ocr-eng python3-opencv python3-pytesseract
```

The following example demonstrates a pipeline designed to recognize a single line of printed English text.

```python
import cv2
import pytesseract

# Load the captured image
image = cv2.imread("document.jpg")

if image is None:
    raise FileNotFoundError("Image not found")

# Convert image to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Apply adaptive Gaussian thresholding
processed = cv2.adaptiveThreshold(
    gray,
    255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11,
    2
)

# Detect and recognize a single line of text
text = pytesseract.image_to_string(
    processed,
    lang="eng",
    config="--psm 7"
)

# Remove unnecessary surrounding whitespace
text = text.strip()

print(text)
```

*Listing 1. Basic OCR pipeline using OpenCV and Tesseract, based on the functions described in [2] and [5].*

The grayscale conversion and adaptive thresholding operations represent the preprocessing stage of the pipeline.

The adaptive thresholding function uses a block size of 11, meaning that each pixel's threshold is calculated using an 11 × 11 neighborhood. The constant C, set to 2, is subtracted from the Gaussian-weighted neighborhood intensity. These parameters determine how local image contrast influences the resulting binary image [2].

The pytesseract function performs text localization and recognition through the Tesseract engine. PSM 7 is selected because the example assumes that the input contains one line of text. Finally, the strip() function performs basic postprocessing by removing unnecessary whitespace surrounding the extracted text.

The thresholding parameters are starting values and may need adjustment depending on image resolution, lighting, and character size.

## 3.4 Example Input and Output

Consider an image containing the following printed sentence:

"Optical character recognition converts images into text."

<!-- Insert an actual input image here after running Listing 1 -->

*Figure 3. Sample input image containing a single line of printed text.*

For a clear and correctly oriented input image, the expected terminal output is:

```text
Optical character recognition converts images into text.
```

The output is stored as a Python string rather than an image. This allows the extracted information to be passed directly into other software components, including translation services, dictionaries, and text-to-speech engines.

# 4. Common Challenges and Limitations

Although OCR can achieve accurate results under controlled conditions, recognizing text from camera images introduces several challenges.

## 4.1 Lighting and Image Quality

Uneven lighting, shadows, and reflections can reduce the contrast between text and its background. This is particularly relevant when reading highlighted text because different marker colors may affect the appearance of the characters.

Adaptive thresholding and controlled illumination can help improve contrast. However, preprocessing cannot reliably recover information that has already been lost due to severe blur or low resolution.

## 4.2 Text Orientation and Formatting

Images captured at an angle may contain rotated or distorted text. Curved pages can also cause characters and lines to appear unevenly aligned, making segmentation more difficult.

Rotation correction and perspective transformations can address some geometric distortions. However, curved surfaces may require more advanced correction techniques. Handwritten text also presents additional challenges because character shapes vary significantly between individuals [4].

## 4.3 Evaluating Recognition Accuracy

OCR performance can be evaluated by comparing recognized text with a manually verified reference, commonly referred to as ground truth.

One useful metric is Character Error Rate (CER), which measures the number of character substitutions, deletions, and insertions relative to the number of characters in the reference text [6].

CER = (S + D + I) / N

Where:

- S = number of character substitutions
- D = number of character deletions
- I = number of character insertions
- N = number of characters in the reference text

For example, if OCR produces two incorrect characters in a reference containing 40 characters, with no additional insertions or deletions, the CER is 5%.

This metric allows developers to compare different preprocessing techniques, camera configurations, and OCR settings using quantitative results.

# 5. OCR on Embedded Systems

OCR can also be implemented on embedded computing platforms such as the Raspberry Pi 5. Unlike cloud-based recognition services, a locally installed OCR engine can process images without requiring an internet connection.

A Raspberry Pi connected to a compatible camera module can capture images using the Picamera2 Python library [7]. These images can then be processed using OpenCV and passed to Tesseract for recognition.

For a portable assistive reading device, the processing sequence may consist of:

1. Capturing an image of the selected text.
2. Cropping and preprocessing the relevant image region.
3. Extracting text using Tesseract.
4. Passing the extracted text to a translation or dictionary module.
5. Generating audible output through text-to-speech.

This architecture is relevant to assistive devices such as Mark-My-Words, which aims to provide translation and reading assistance for highlighted physical text.

However, embedded implementations must consider processing latency, power consumption, and available computational resources. Processing only the relevant text region rather than an entire page can reduce unnecessary computation.

Performance can be evaluated by measuring recognition accuracy and the elapsed time between image capture and text extraction. Testing under different lighting conditions, camera distances, and highlight colors can help determine whether the system is suitable for practical use.

# 6. Conclusion

Optical Character Recognition bridges the gap between physical text and digital information by converting visual patterns into machine-readable characters. A typical OCR pipeline involves image preprocessing, text detection, character recognition, and postprocessing.

Tools such as OpenCV and Tesseract allow developers to implement OCR pipelines without building recognition algorithms from scratch. When combined with embedded platforms such as the Raspberry Pi, these tools can support portable applications involving translation, document processing, and assistive reading.

Although image quality, lighting, and text orientation can affect recognition accuracy, appropriate preprocessing, segmentation settings, and systematic testing can improve the reliability of an OCR system.

# 7. References

[1] R. Smith, "An Overview of the Tesseract OCR Engine," in Proc. Ninth International Conference on Document Analysis and Recognition (ICDAR), 2007. doi: 10.1109/ICDAR.2007.4376991. [Online]. Available: https://research.google/pubs/an-overview-of-the-tesseract-ocr-engine/

[2] OpenCV, "Image Thresholding," OpenCV Documentation. [Online]. Available: https://docs.opencv.org/4.x/d7/d4d/tutorial_py_thresholding.html

[3] Tesseract OCR, "Tesseract Open Source OCR Engine," GitHub. [Online]. Available: https://github.com/tesseract-ocr/tesseract

[4] Tesseract OCR, "Improving the Quality of the Output," Tesseract Documentation. [Online]. Available: https://tesseract-ocr.github.io/tessdoc/ImproveQuality.html

[5] M. A. Hoffmann, et al., "Python-Tesseract," GitHub. [Online]. Available: https://github.com/madmaze/pytesseract

[6] OCR-D, "Quality Assurance in OCR-D." [Online]. Available: https://ocr-d.de/en/spec/ocrd_eval

[7] Raspberry Pi, "Camera Software," Raspberry Pi Documentation. [Online]. Available: https://www.raspberrypi.com/documentation/accessories/camera-software.html
