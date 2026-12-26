This project benchmarks different pre-trained models, among which are one Convolutional Neural Network (CNN) and four transformers, on the BreakHis database of breast cancer histopathology microscope images.

The detailed description of the project is kept in the file 'BreakHis data interpretation', a PDF file (A docx version is available as well).

<p align="center">
  <img src="images/breast cancer classes.png" alt="if the following image didnt show then this text should be seen" width="700">
</p>

A lot of data analysis was done on the first 5 models benchmarked. For example, a Grad-CAM was used to analyze why certain models failed on specific tumor types (mentionned in paper):

<p align="center">
  <img src="images/grad-CAM.png" alt="if the following image didnt show then this text should be seen" width="700">
</p>
