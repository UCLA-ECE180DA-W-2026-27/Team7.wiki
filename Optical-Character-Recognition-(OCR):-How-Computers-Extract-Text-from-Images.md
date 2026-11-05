# # Context

This article will explain how Optical Character Recognition (OCR) allows computers to identify and extract text from images and physical documents. It will cover the main stages of an OCR pipeline, including image preprocessing, text detection, character recognition, and postprocessing. It will also explore tools such as OpenCV and Tesseract OCR, along with common challenges involving lighting, image quality, and recognition accuracy. Finally, the article will examine how OCR can be implemented on embedded systems such as the Raspberry Pi to support applications like real-time translation and assistive reading devices.

# 1. Introduction

Optical Character Recognition (OCR) is a technology that allows computers to extract written or printed text from images, scanned documents, and other visual sources. When a camera captures an image of a document, the computer initially stores it as pixels rather than editable text. OCR converts those visual patterns into machine-readable characters that can be searched, edited, translated, or processed by other applications.

OCR is widely used for document digitization, automated data entry, license plate recognition, and translation. It also plays an important role in assistive technology, allowing text captured from physical objects to be converted into speech for users with visual impairments or reading difficulties. By combining OCR with small computers such as the Raspberry Pi, developers can build portable systems that interpret text from the physical environment.

# 2. How Does OCR Work?
An OCR system generally performs several operations to convert an image into readable text. Although implementations differ, the process can be divided into four main stages: image preprocessing, text detection, character recognition, and postprocessing.

<img width="738" height="279" alt="image" src="https://github.com/user-attachments/assets/e61ffb67-1261-4316-af3f-fa3c0c2ed12b" />

Figure 1. General OCR pipeline showing image capture, preprocessing, text detection, character recognition, postprocessing, and extracted text.

## 2.1 Image Preprocessing
Before recognizing text, an OCR system may preprocess an image to improve its readability. Camera images can contain shadows, uneven lighting, blurred characters, or background objects that interfere with recognition.

One common technique is grayscale conversion, which transforms a color image into a single channel representing pixel intensity. Since text recognition often relies on contrast between characters and their background, grayscale images can simplify subsequent processing.

Another technique is thresholding, which separates text from its background based on pixel intensity. In binary thresholding, pixels above a specified threshold are assigned one value, while pixels below it are assigned another. This can produce an image containing black text on a white background.

However, a single threshold may perform poorly when lighting varies across an image. Adaptive thresholding addresses this by calculating separate thresholds for smaller image regions, making it useful when a document contains shadows or uneven illumination.

Other preprocessing techniques include noise reduction, rotation correction, and perspective transformation. These operations can improve text visibility, although excessive preprocessing may remove useful character details.

<img width="446" height="416" alt="image" src="https://github.com/user-attachments/assets/6bfd00fe-3274-420b-99cf-4c6fb0c0cb88" />

Figure 2. Comparison of an original image, grayscale conversion, and thresholding to illustrate common OCR preprocessing techniques.

## 2.2 Text Detection

After preprocessing, the OCR system must determine where text appears within the image. This process is called text detection or text localization.

Text detection identifies regions containing words, lines, or paragraphs while separating them from unrelated objects. Traditional techniques may analyze edges, connected components, and spacing to locate possible text regions. More advanced systems use machine learning models trained to identify text under different visual conditions.

For example, an image of a textbook page may contain paragraphs, diagrams, and mathematical equations. The OCR system must distinguish the text regions from surrounding visual elements before attempting recognition.

Depending on the OCR engine, text detection may be performed automatically through internal page segmentation rather than requiring a separate external model.

## 2.3 Character Recognition

Once text regions have been identified, the OCR engine attempts to recognize the characters they contain.

Early OCR systems commonly used template matching, comparing character shapes against stored patterns. This approach worked reasonably well with consistent fonts but struggled with unfamiliar typefaces, distorted characters, or variations in appearance.

Modern OCR engines often use machine learning to recognize visual patterns. These models learn features that help distinguish letters, numbers, and symbols without relying exclusively on predefined templates.

For example, the lowercase letter "l", uppercase letter "I", and number "1" can look nearly identical in certain fonts. Recognition systems may use both visual features and surrounding character sequences to determine the most likely interpretation.

## 2.4 Postprocessing

OCR output may contain errors even after the recognition stage. Postprocessing attempts to improve the extracted text by correcting mistakes and restoring meaningful formatting.

One approach uses dictionaries or language-based processing to identify unlikely character sequences. For example, a recognition result of "he11o" could potentially be corrected to "hello" based on its surrounding context.

Postprocessing may also involve adjusting spaces, reconstructing paragraphs, or preserving the document's original layout.

The required processing depends on the application. A document scanner may prioritize retaining paragraph structure, while a translation device may prioritize extracting the correct sequence of words.

# 3. OCR Software Tools

Two commonly used tools for developing OCR applications are OpenCV and Tesseract OCR. They perform different functions but can be combined into a single processing pipeline.

## 3.1 OpenCV

OpenCV is an open-source computer vision library that provides tools for processing and analyzing images. Although it is not primarily an OCR engine, it includes functions that can prepare images for text recognition.

Developers can use OpenCV to perform grayscale conversion, noise reduction, thresholding, image cropping, and geometric transformations.

For example, when a camera captures a document under uneven lighting, OpenCV can apply adaptive thresholding before passing the image to a recognition engine.

## 3.2 Tesseract OCR

Tesseract is an open-source OCR engine that recognizes printed text from images and scanned documents. It supports numerous languages and can be integrated into applications using command-line tools or programming interfaces.

Modern versions of Tesseract use neural-network-based recognition, including Long Short-Term Memory (LSTM) networks, to recognize text sequences.

Tesseract also provides Page Segmentation Modes (PSMs) that control how the engine interprets the structure of an image. For example, PSM 6 assumes a single uniform block of text, while PSM 7 treats the image as a single text line.

These settings are useful when the developer already knows the approximate layout of the text being captured.

## 3.3 Combining OpenCV and Tesseract in Python

A basic OCR pipeline can be implemented using OpenCV for image preprocessing and the pytesseract Python wrapper for text recognition.

import cv2
import pytesseract

%% Load the captured image
image = cv2.imread("document.jpg")

%% Convert image to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

%% Apply adaptive thresholding
processed = cv2.adaptiveThreshold(
    gray,
    255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11,
    2
)

# Extract text using Tesseract
text = pytesseract.image_to_string(processed)

print(text)





