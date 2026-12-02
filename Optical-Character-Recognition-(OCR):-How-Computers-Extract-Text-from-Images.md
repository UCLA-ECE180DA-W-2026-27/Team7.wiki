# 1. Introduction

Optical character recognition (OCR) converts text in an image into machine-readable characters. A photograph stores pixel values. OCR turns those values into text that software can search, edit, translate, or read aloud.

Team 7’s Mark-My-Words capstone applies OCR to assistive reading. A reader marks the words they want the device to process. The system finds those highlights, recognizes the enclosed text, and can pass the result to translation or speech. This article follows that process from camera input to recognized text and shows how to reproduce a recognition check on two saved crops.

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

![Original grayscale image alongside global, adaptive mean, and adaptive Gaussian thresholding](https://docs.opencv.org/4.13.0/ada_threshold.jpg)

*Figure 2. Comparison of an original grayscale image, global thresholding, adaptive mean thresholding, and adaptive Gaussian thresholding. Source [2], OpenCV documentation.*

Other preprocessing techniques include noise reduction, rotation correction, and perspective transformation. However, excessive preprocessing may remove useful character details.

## 2.2 Text Detection

Text detection, also called localization, identifies where words, lines, or paragraphs appear in an image. A full-page OCR system may use connected components and spacing to group text before recognition [1]. Mark-My-Words first uses highlight color to identify the regions requested by the reader. Tesseract then segments the text within each supplied crop.

## 2.3 Character Recognition

Early Tesseract used character segmentation, feature extraction, and classification [1]. Tesseract 4 introduced a recognition engine based on long short-term memory (LSTM), a type of recurrent neural network [3]. It processes visual features from a text line as a sequence, so the prediction at one position can draw on information from nearby positions. This helps when characters are tightly spaced or when shapes such as uppercase I, lowercase l, and the numeral 1 look similar.

## 2.4 Postprocessing

Postprocessing prepares recognized text for use. It can trim extra whitespace, restore line breaks, or use a dictionary to flag likely errors. A spelling correction might change “he11o” to “hello,” but rules that alter the output can also corrupt names or technical terms. The capstone recognition check uses whitespace trimming before comparison.

# 3. OCR Software Tools

## 3.1 OpenCV

OpenCV provides the image operations used to prepare input for recognition, including color conversion, cropping, resizing, and thresholding. Figure 2 shows how its thresholding methods behave on the same grayscale image [2].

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

The example uses OpenCV for preprocessing and the pytesseract Python wrapper to call Tesseract [5].

Install the dependencies on Raspberry Pi OS with these commands.

```bash
sudo apt update
sudo apt install tesseract-ocr tesseract-ocr-eng python3-opencv python3-pip python3-venv

python3 -m venv --system-site-packages ocr-env
source ocr-env/bin/activate
pip install pytesseract
```

Save a tightly cropped image of one printed English line as `document.jpg`. Listing 1 applies the same core preprocessing operations used for the capstone crops.

```python
import cv2
import pytesseract

image = cv2.imread("document.jpg")
if image is None:
    raise FileNotFoundError("Could not read document.jpg")

gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
height = gray.shape[0]
scale = min(3, max(1, 60 / height), 120 / height)
interpolation = cv2.INTER_AREA if scale < 1 else cv2.INTER_CUBIC
gray = cv2.resize(gray, None, fx=scale, fy=scale, interpolation=interpolation)
_, binary = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY | cv2.THRESH_OTSU)
processed = cv2.copyMakeBorder(
    binary, 12, 12, 12, 12, cv2.BORDER_CONSTANT, value=255
)
if not cv2.imwrite("processed.png", processed):
    raise OSError("Could not write processed.png")

text = pytesseract.image_to_string(processed, lang="eng", config="--psm 7")
print(text.strip())
```

*Listing 1. Single-line OCR in Python using OpenCV and Tesseract [2], [5].*

The supplied crop defines the region of interest. Grayscale conversion, resizing, thresholding, and padding prepare it for recognition. Otsu’s method selects one threshold from the image histogram by minimizing the combined variance within the dark and light pixel groups [2]. The zero supplied to `threshold()` is a placeholder for the automatically selected threshold. A 12-pixel white border leaves space around the glyphs.

`image_to_string()` runs recognition with English language data and PSM 7. The final call to `strip()` removes whitespace at the ends. For an unevenly lit crop, adaptive Gaussian thresholding is another option. With a block size of 11 and a constant of 2, it uses an 11 by 11 pixel neighborhood and subtracts 2 from its Gaussian-weighted intensity to determine each local threshold [2].

## 3.4 Experimental Input and Output

Team 7’s Mark-My-Words prototype uses yellow highlights to select which printed text to read. In the saved camera example, the target phrase was **DO NOT BEND**. Figure 3 shows the captured scene with the pipeline’s two detection boxes drawn over it.

![Camera image with red boxes marking DO NOT and BEND]
<img width="2759" height="2456" alt="regions" src="https://github.com/user-attachments/assets/82c6bd13-aa2f-4328-abf8-af7d6c30bac0" />

*Figure 3. Mark-My-Words highlight localization. Red boxes identify the two regions selected for recognition.*

In the project’s `mmw/ocr.py`, `find_highlights()` converts the color image to HSV, masks the yellow range, and uses morphological operations to clean up the mask before finding contours. The pipeline orders the resulting boxes by row and then horizontally within each row. `preprocess()` converts each crop to grayscale, rescales it, uses Otsu’s method to choose a threshold, and adds a white border. Figure 4 shows the saved inputs passed to Tesseract.

![Binary OCR input containing DO NOT)
<img width="502" height="144" alt="001-ocr" src="https://github.com/user-attachments/assets/ce733818-76f3-42e0-9ca4-0ad4af2957e6" />


![Binary OCR input containing BEND]
<img width="315" height="144" alt="002-ocr" src="https://github.com/user-attachments/assets/562c59ea-8a6e-4880-acc8-e0b28df8ca3f" />


*Figure 4. Preprocessed recognition inputs for (a) DO NOT and (b) BEND, shown in reading order.*

To reproduce the recognition check, save the two crops in the current directory and run Tesseract with English language data and single-line segmentation. The following commands were run locally with Tesseract 5.5.5.

```bash
tesseract 001-ocr.png stdout -l eng --psm 7
tesseract 002-ocr.png stdout -l eng --psm 7
```

| Input | Reference text | Observed output | Character error rate |
| --- | --- | --- | --- |
| `001-ocr.png` | DO NOT | DO NOT | 0% |
| `002-ocr.png` | BEND | BEND | 0% |

For scoring, surrounding whitespace was trimmed and the internal space in `DO NOT` was retained. Both outputs matched their references exactly. This check measures recognition on two saved crops. The localization overlay records the earlier detection stage, while full pipeline accuracy and Raspberry Pi performance require separate measurements.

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

```math
\mathrm{CER} = \frac{S+D+I}{N}
```

Here, $S$, $D$, and $I$ count substitutions, deletions, and insertions in a minimum edit alignment. $N$ is the number of characters in the reference. Multiply the ratio by 100 to express it as a percentage.

For example, two character substitutions in a reference containing 40 characters would produce a CER of 5%, assuming no insertions or deletions.

This metric allows developers to quantitatively compare preprocessing techniques, camera configurations, and OCR settings.

# 5. OCR on Embedded Systems

OCR can be implemented on embedded computing platforms such as the Raspberry Pi 5. Unlike cloud-based recognition services, a locally installed OCR engine can process images without requiring an internet connection.

A Raspberry Pi with a compatible camera can capture images through Picamera2 [7]. Figure 5 shows how the captured image moves through localization, preprocessing, and recognition before its text can be translated, looked up, or read aloud.

```mermaid
flowchart LR
    A["Camera"] --> B["Raspberry Pi"]
    B --> C["OpenCV: localize and preprocess"]
    C --> D["Tesseract OCR"]
    D --> E["Optional translation or lookup"]
    E --> F["Text-to-Speech"]
    F --> G["Speaker"]
```

*Figure 5. Proposed embedded OCR architecture for a portable assistive reading device.*

In Mark-My-Words, selecting a highlight gives the reader control over what reaches the translation or speech stage. If the detector misses a highlight, even a strong recognizer has no input for that region. If the detector includes neighboring text, the recognizer can return extra words that then reach the speech stage.

Embedded implementations must consider processing latency, power consumption, and available computational resources. Processing only the relevant text region rather than an entire page can reduce unnecessary computation.

Performance can be evaluated by measuring recognition accuracy and the elapsed time between image capture and text extraction. Testing under different lighting conditions, camera distances, and highlight colors can help determine whether the system is suitable for practical use.

# 6. Conclusion

OpenCV and Tesseract give a portable reading device a practical route from a highlighted photograph to machine-readable text. In the saved Mark-My-Words example, both preprocessed regions matched their reference text exactly. Evaluating the device in use would extend this test to highlight selection, recognition across varied scenes, and the time from capture to audible feedback.

# 7. References

[1] R. Smith, "An Overview of the Tesseract OCR Engine," in Proc. Ninth International Conference on Document Analysis and Recognition (ICDAR), 2007. doi: 10.1109/ICDAR.2007.4376991. [Online]. [Available](https://research.google/pubs/an-overview-of-the-tesseract-ocr-engine/)

[2] OpenCV, "Image Thresholding," OpenCV Documentation. [Online]. [Available](https://docs.opencv.org/4.x/d7/d4d/tutorial_py_thresholding.html)

[3] Tesseract OCR, "Tesseract Open Source OCR Engine." [Online]. [Available](https://github.com/tesseract-ocr/tesseract)

[4] Tesseract OCR, "Improving the Quality of the Output," Tesseract Documentation. [Online]. [Available](https://tesseract-ocr.github.io/tessdoc/ImproveQuality.html)

[5] Python-Tesseract, "Python-Tesseract Documentation." [Online]. [Available](https://github.com/madmaze/pytesseract)

[6] OCR-D, "Quality Assurance in OCR-D." [Online]. [Available](https://ocr-d.de/en/spec/ocrd_eval)

[7] Raspberry Pi, "Camera Software," Raspberry Pi Documentation. [Online]. [Available](https://www.raspberrypi.com/documentation/accessories/camera-software.html)
