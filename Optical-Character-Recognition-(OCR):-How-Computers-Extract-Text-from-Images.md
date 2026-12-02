# 1. Introduction

Optical Character Recognition (OCR) is a technology that allows computers to extract written or printed text from images, scanned documents, and other visual sources. When a camera captures an image of a document, the computer initially stores it as pixels rather than editable text. OCR converts those visual patterns into machine-readable characters that can be searched, edited, translated, or processed by other applications.
OCR is widely used for document digitization, automated data entry, license plate recognition, and translation. It also plays an important role in assistive technology, allowing text captured from physical objects to be converted into speech for users with visual impairments or reading difficulties. By combining OCR with small computers such as the Raspberry Pi, developers can build portable systems that interpret text from the physical environment.

This article explains the main stages of an OCR pipeline and shows how OpenCV and Tesseract can be used together. It also examines how OCR can support translation and assistive reading on a Raspberry Pi, using Team 7’s Mark-My-Words project as an example.

# 2. How Does OCR Work?

An OCR system generally performs several operations to convert an image into readable text. Although implementations differ, the process can be divided into four main stages, which are image preprocessing, text detection, character recognition, and postprocessing [1]. Figure 1 shows the stages from image capture to extracted text.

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

One common technique is grayscale conversion, which transforms a color image into a single channel representing pixel intensity. This simplifies processing when recognition depends on contrast between the characters and background.

Another technique is binary thresholding, which assigns pixels to black or white based on their intensity. This can produce black text on a white background.

However, a single threshold may perform poorly when lighting varies across an image. Adaptive thresholding addresses this by calculating separate thresholds for smaller image regions, making it useful when a document contains shadows or uneven illumination [2].

Other preprocessing techniques include noise reduction, rotation correction, and perspective transformation. These operations can improve text visibility, although excessive preprocessing may remove useful character details.

![Original grayscale image alongside global, adaptive mean, and adaptive Gaussian thresholding](https://docs.opencv.org/4.13.0/ada_threshold.jpg)

*Figure 2. Comparison of an original grayscale image, global thresholding, adaptive mean thresholding, and adaptive Gaussian thresholding. Source [2], OpenCV documentation.*

## 2.2 Text Detection

After preprocessing, the OCR system must determine where text appears within the image. This process is called text detection or text localization.

Text detection identifies regions containing words, lines, or paragraphs while separating them from unrelated objects. Traditional methods can use connected components and spacing to group text [1].

For example, an image of a textbook page may contain paragraphs, diagrams, and mathematical equations. The OCR system must distinguish the text regions from surrounding visual elements before attempting recognition.

An OCR engine can group lines through internal page segmentation. Mark-My-Words first uses highlight color to find the region the reader selected, then passes that crop to Tesseract.

## 2.3 Character Recognition

Once text regions have been identified, the OCR engine attempts to recognize the characters they contain.

Early OCR systems commonly used template matching, comparing character shapes against stored patterns. This approach worked reasonably well with consistent fonts but struggled with unfamiliar typefaces, distorted characters, or variations in appearance.

Earlier versions of Tesseract segmented characters, extracted features, and classified them individually [1]. Tesseract 4 introduced a long short-term memory (LSTM) engine [3]. An LSTM is a type of recurrent neural network that processes the visual features of a text line in sequence. This lets the model use information from nearby positions as it predicts each character.

For example, the lowercase letter "l", uppercase letter "I", and number "1" can look nearly identical in certain fonts. Recognition systems may use both visual features and surrounding character sequences to determine the most likely interpretation.

## 2.4 Postprocessing

OCR output may contain errors even after the recognition stage. Postprocessing attempts to improve the extracted text by correcting mistakes and restoring meaningful formatting.

One approach uses dictionaries or language-based processing to identify unlikely character sequences. For example, a recognition result of "he11o" could potentially be corrected to "hello" based on its surrounding context.

The required processing depends on the application. A document scanner may prioritize retaining paragraph structure, while a translation device may prioritize extracting the correct sequence of words.

# 3. OCR Software Tools

Two commonly used tools for developing OCR applications are OpenCV and Tesseract OCR. They perform different functions but can be combined into a single processing pipeline.

## 3.1 OpenCV

OpenCV is an open-source computer vision library that provides tools for processing and analyzing images.

Developers can use OpenCV to perform grayscale conversion, noise reduction, thresholding, image cropping, and geometric transformations.

## 3.2 Tesseract OCR

Tesseract is an open-source OCR engine that recognizes printed text from images and scanned documents. It supports numerous languages and can be integrated into applications using command-line tools or programming interfaces [3].

Tesseract also provides Page Segmentation Modes (PSMs) that control how the engine interprets the structure of an image. For example, PSM 6 assumes a single uniform block of text, while PSM 7 treats the image as a single text line [4].

These settings are useful when the developer already knows the approximate layout of the text being captured.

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

<img width="560" alt="Highlighted text with red boxes around DO NOT and BEND" src="https://github.com/user-attachments/assets/82c6bd13-aa2f-4328-abf8-af7d6c30bac0" />

*Figure 3. Mark-My-Words highlight localization. Red boxes identify the two regions selected for recognition.*

In the project’s `mmw/ocr.py`, `find_highlights()` converts the color image to HSV, masks the yellow range, and uses morphological operations to clean up the mask before finding contours. The pipeline orders the resulting boxes by row and then horizontally within each row. `preprocess()` converts each crop to grayscale, rescales it, uses Otsu’s method to choose a threshold, and adds a white border. Figure 4 shows the saved inputs passed to Tesseract.

<img width="502" height="144" alt="Figure 4(a), preprocessed crop reading DO NOT" src="https://github.com/user-attachments/assets/ce733818-76f3-42e0-9ca4-0ad4af2957e6" />

<img width="315" height="144" alt="Figure 4(b), preprocessed crop reading BEND" src="https://github.com/user-attachments/assets/562c59ea-8a6e-4880-acc8-e0b28df8ca3f" />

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
