This project benchmarks different pre-trained models, among which are one Convolutional Neural Network (CNN) and four transformers, on the BreakHis database of breast cancer histopathology microscope images.

The detailed description of the project is kept in the file 'BreakHis data interpretation', a PDF file (A docx version is available as well).

<p align="center">
  <img src="images/breast cancer classes.png" alt="if the following image didnt show then this text should be seen" width="700">
</p>

Which can also be displayed in a table:

<p align="center">
  <img src="images/AUC table.png" alt="if the following image didnt show then this text should be seen" width="700">
</p>

A lot of data analysis was done on the first 5 models benchmarked. For example, a Grad-CAM was used to analyze why certain models failed on specific tumor types (mentionned in paper):

<p align="center">
  <img src="images/grad-CAM.png" alt="if the following image didnt show then this text should be seen" width="700">
</p>

We then followed by adding a few more frontier models to the benchmark, yet did not thoroughly analyze them.
We followed through with four transformers:

<p align="center">
  <img src="images/AUC table full.png" alt="if the following image didnt show then this text should be seen" width="700">
</p>

The Area-Under-Curve (AUC) per frozen model can be seen in the following graph, for all frozen models:

<p align="center">
  <img src="images/AUC per frozen model.png" alt="if the following image didnt show then this text should be seen" width="700">
</p>
