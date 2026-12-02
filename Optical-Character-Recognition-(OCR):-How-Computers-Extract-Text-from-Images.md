
# 1. Introduction

Optical Character Recognition (OCR) is a technology that allows computers to extract written or printed text from images, scanned documents, and other visual sources. When a camera captures an image of a document, the computer initially stores it as pixels rather than editable text. OCR converts these visual patterns into machine-readable characters that can be searched, edited, translated, or processed by other applications.

OCR is widely used for document digitization, automated data entry, license plate recognition, and translation. It also plays an important role in assistive technology, allowing physical text to be converted into speech for users with visual impairments or reading difficulties.

This article explains the main stages of an OCR pipeline, demonstrates how OpenCV and Tesseract can be combined, and discusses common recognition challenges. It also examines how OCR can be implemented on embedded systems such as the Raspberry Pi to support portable translation and assistive reading devices.

# 2. How Does OCR Work?

An OCR system generally performs several operations to convert an image into readable text. Although implementations differ, the process can be divided into four main stages: image preprocessing, text detection, character recognition, and postprocessing [1]. Figure 1 illustrates the relationship between these stages.

```mermaid
flowchart TD
    A["Image Capture"] --> B["Image Preprocessing"]
    B --> C["Text Detection"]
    C --> D["Character Recognition"]
    D --> E["Postprocessing"]
    E --> F["Extracted Text"]
```

*Figure 1. General OCR pipeline illustrating the stages involved in converting an image into machine-readable text.*

## 2.1 Image Preprocessing

Before recognizing text, an OCR system may preprocess an image to improve its readability. Camera images can contain shadows, uneven lighting, blurred characters, or background objects that interfere with recognition.

One common technique is grayscale conversion, which transforms a color image into a single channel representing pixel intensity. Since text recognition often relies on contrast between characters and their background, grayscale images can simplify subsequent processing.

Another technique is thresholding, which separates text from its background based on pixel intensity. In binary thresholding, pixels above a specified threshold are assigned one value, while pixels below it are assigned another.

A single threshold may perform poorly when lighting varies across an image. Adaptive thresholding addresses this by calculating local thresholds using neighboring pixels [2]. As shown in Figure 2, this can preserve text that might otherwise be lost when a global threshold is applied.

<img width="446" height="416" alt="Comparison of thresholding techniques" src="https://github.com/user-attachments/assets/6bfd00fe-3274-420b-99cf-4c6fb0c0cb88" />

*Figure 2. Comparison of an original grayscale image, global thresholding, adaptive mean thresholding, and adaptive Gaussian thresholding. Source: OpenCV documentation [2].*

Other preprocessing techniques include noise reduction, rotation correction, and perspective transformation. However, excessive preprocessing may remove useful character details.

## 2.2 Text Detection

After preprocessing, the OCR system must determine where text appears within the image. This process is called text detection or text localization.

Text detection identifies regions containing words, lines, or paragraphs while separating them from unrelated objects. Traditional techniques may analyze edges, connected components, and spacing to locate possible text regions.

For example, an image of a textbook page may contain paragraphs, diagrams, and mathematical equations. The OCR system must distinguish relevant text regions from surrounding visual elements before attempting recognition.

Depending on the OCR engine, text detection may be performed automatically through internal page segmentation rather than requiring a separate external model [1].

## 2.3 Character Recognition

Once text regions have been identified, the OCR engine attempts to recognize the characters they contain.

Traditional OCR approaches include template matching and feature-based recognition. Template matching compares character shapes against stored patterns, while feature-based recognition examines distinguishing characteristics of letters and symbols. Earlier versions of Tesseract relied on character segmentation, feature extraction, and classification [1].

Modern OCR engines often use machine learning. Tesseract 4 introduced a recognition engine based on Long Short-Term Memory (LSTM) neural networks [3].

An LSTM is a type of recurrent neural network designed to retain information across a sequence. Rather than requiring every character to be isolated before recognition, Tesseract's LSTM engine processes visual features extracted from an entire line of text as an ordered sequence.

For example, the lowercase letter "l", uppercase letter "I", and number "1" can appear nearly identical in certain fonts. By incorporating information from surrounding positions, sequence-based recognition can better distinguish between visually similar characters.

This approach is particularly useful when characters are closely spaced or difficult to separate individually.

## 2.4 Postprocessing

OCR output may contain errors even after recognition. Postprocessing attempts to improve extracted text by correcting mistakes and restoring meaningful formatting.

One approach uses dictionaries or language-based processing to identify unlikely character sequences. For example, a recognition result of "he11o" could potentially be corrected to "hello" based on its surrounding context.

Postprocessing may also involve adjusting spaces and reconstructing paragraphs. However, automatic corrections must be applied carefully because unfamiliar names or technical terms may otherwise be incorrectly modified.

# 3. OCR Software Tools

OpenCV and Tesseract OCR are commonly used tools that perform different functions but can be combined into a single processing pipeline.

## 3.1 OpenCV

OpenCV is an open-source computer vision library that provides tools for processing and analyzing images. Although it is not primarily an OCR engine, it includes functions that prepare images for text recognition.

Developers can use OpenCV to perform grayscale conversion, noise reduction, thresholding, image cropping, and geometric transformations. For example, OpenCV can apply adaptive thresholding to a poorly illuminated document before passing it to a recognition engine [2].

## 3.2 Tesseract OCR

Tesseract is an open-source OCR engine that recognizes text from images and scanned documents. It supports numerous languages and can be integrated into applications using command-line tools or programming interfaces [3].

Tesseract provides Page Segmentation Modes (PSMs) that control how the engine interprets the layout of an image [4]. Table 1 presents several commonly used modes.

| PSM | Assumed Text Layout |
| --- | --- |
| 3 | Automatic page segmentation |
| 6 | Single uniform block of text |
| 7 | Single line of text |
| 8 | Single word |
| 11 | Sparse text |

*Table 1. Selected Tesseract page segmentation modes [4].*

These settings are useful when the approximate layout of the captured text is known. For example, a device designed to recognize one highlighted line may benefit from PSM 7 rather than automatic full-page segmentation.

## 3.3 Combining OpenCV and Tesseract in Python

A basic OCR pipeline can be implemented using OpenCV for preprocessing and the pytesseract Python wrapper for recognition [5].

On Raspberry Pi OS, the required dependencies can be installed using:

```bash
sudo apt update
sudo apt install tesseract-ocr tesseract-ocr-eng python3-opencv python3-pip python3-venv

python3 -m venv --system-site-packages ocr-env
source ocr-env/bin/activate
pip install pytesseract
```

The following example demonstrates OCR on a single line of printed English text.

```python
import cv2
import pytesseract

# Load the captured image
image = cv2.imread("document.jpg")

if image is None:
    raise FileNotFoundError("Image not found")

# Convert the image to grayscale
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

# Save the preprocessed image
cv2.imwrite("processed.jpg", processed)

# Detect and recognize text
text = pytesseract.image_to_string(
    processed,
    lang="eng",
    config="--psm 7"
)

# Remove unnecessary whitespace
text = text.strip()

print(text)
```

*Listing 1. Basic OCR pipeline using OpenCV and Tesseract, based on the functions described in [2] and [5].*

The grayscale conversion and adaptive thresholding operations represent the preprocessing stage. The block size of 11 specifies that each threshold is calculated using an 11 × 11 pixel neighborhood. The constant C, set to 2, is subtracted from the Gaussian-weighted neighborhood intensity [2].

The `image_to_string()` function invokes Tesseract to perform text localization and recognition. PSM 7 is selected because the input is assumed to contain a single line of text. Finally, `strip()` performs basic postprocessing by removing surrounding whitespace.

These thresholding parameters are starting values and may require adjustment depending on lighting, image resolution, and character size.

## 3.4 Example Input and Output

Consider a camera image containing the following printed sentence:

> Optical character recognition converts images into text.

When the image is correctly oriented and sufficiently clear, the expected terminal output from Listing 1 is:

```text
Optical character recognition converts images into text.
```

The output is stored as a Python string, allowing it to be passed directly into translation, dictionary, or text-to-speech modules.

The saved `processed.jpg` image can also be examined to determine whether thresholding successfully preserved the original characters.

# 4. Common Challenges and Limitations

## 4.1 Lighting and Image Quality

Uneven lighting, shadows, and reflections can reduce the contrast between text and its background. This is particularly relevant when reading highlighted text because marker colors can affect the appearance of characters.

Adaptive thresholding and controlled illumination can improve contrast. However, preprocessing cannot reliably recover information already lost through severe blur or insufficient image resolution.

## 4.2 Text Orientation and Formatting

Images captured at an angle may contain rotated or distorted text. Curved book pages can also cause characters and lines to appear unevenly aligned.

Rotation correction and perspective transformations can address some geometric distortions. However, curved surfaces may require more advanced correction techniques. Handwriting presents additional challenges because character shapes vary significantly between individuals [4].

## 4.3 Evaluating Recognition Accuracy

OCR performance can be evaluated by comparing recognized text with a manually verified reference, commonly referred to as ground truth.

One useful metric is Character Error Rate (CER), which measures the number of character substitutions, deletions, and insertions relative to the reference text [6].

$$
CER = \frac{S+D+I}{N}
$$

Where:

- S = Number of character substitutions
- D = Number of character deletions
- I = Number of character insertions
- N = Number of characters in the reference text

For example, two character substitutions in a reference containing 40 characters would produce a CER of 5%, assuming no insertions or deletions.

This metric allows developers to quantitatively compare preprocessing techniques, camera configurations, and OCR settings.

# 5. OCR on Embedded Systems

OCR can be implemented on embedded computing platforms such as the Raspberry Pi 5. Unlike cloud-based recognition services, a locally installed OCR engine can process images without requiring an internet connection.

A Raspberry Pi connected to a compatible camera module can capture images using the Picamera2 Python library [7]. These images can then be processed using OpenCV and passed to Tesseract for recognition.

For a portable assistive reading device, the processing sequence may consist of:

1. Capturing an image of the selected text.
2. Cropping and preprocessing the relevant image region.
3. Extracting text using Tesseract.
4. Passing extracted text to a translation or dictionary module.
5. Generating audible output through text-to-speech.

```mermaid
flowchart LR
    A["Camera"] --> B["Raspberry Pi"]
    B --> C["OpenCV"]
    C --> D["Tesseract OCR"]
    D --> E["Translation / Dictionary"]
    E --> F["Text-to-Speech"]
    F --> G["Speaker"]
```

*Figure 3. Proposed embedded OCR architecture for a portable assistive reading device.*

The architecture shown in Figure 3 is relevant to Mark-My-Words, an assistive device designed to provide translation and reading assistance for highlighted physical text.

Embedded implementations must consider processing latency, power consumption, and available computational resources. Processing only the relevant text region rather than an entire page can reduce unnecessary computation.

Performance can be evaluated by measuring recognition accuracy and the elapsed time between image capture and text extraction. Testing under different lighting conditions, camera distances, and highlight colors can help determine whether the system is suitable for practical use.

# 6. Conclusion

Optical Character Recognition bridges the gap between physical text and digital information by converting visual patterns into machine-readable characters.

Tools such as OpenCV and Tesseract allow developers to implement OCR pipelines without building recognition algorithms from scratch. When combined with embedded platforms such as the Raspberry Pi, these tools can support portable translation and assistive reading applications.

Although lighting, image quality, and text orientation affect recognition accuracy, appropriate preprocessing, segmentation settings, and systematic testing can improve the reliability of an OCR system.

# 7. References

[1] R. Smith, "An Overview of the Tesseract OCR Engine," in Proc. Ninth International Conference on Document Analysis and Recognition (ICDAR), 2007. doi: 10.1109/ICDAR.2007.4376991. [Online]. Available: https://research.google/pubs/an-overview-of-the-tesseract-ocr-engine/

[2] OpenCV, "Image Thresholding," OpenCV Documentation. [Online]. Available: https://docs.opencv.org/4.x/d7/d4d/tutorial_py_thresholding.html

[3] Tesseract OCR, "Tesseract Open Source OCR Engine." [Online]. Available: https://github.com/tesseract-ocr/tesseract

[4] Tesseract OCR, "Improving the Quality of the Output," Tesseract Documentation. [Online]. Available: https://tesseract-ocr.github.io/tessdoc/ImproveQuality.html

[5] Python-Tesseract, "Python-Tesseract Documentation." [Online]. Available: https://github.com/madmaze/pytesseract

[6] OCR-D, "Quality Assurance in OCR-D." [Online]. Available: https://ocr-d.de/en/spec/ocrd_eval

[7] Raspberry Pi, "Camera Software," Raspberry Pi Documentation. [Online]. Available: https://www.raspberrypi.com/documentation/accessories/camera-software.html
