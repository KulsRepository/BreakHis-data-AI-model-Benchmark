This project benchmarks different pre-trained models, among which are one Convolutional Neural Network (CNN) and four transformers, on the BreakHis database of breast cancer histopathology microscope images.

The detailed description of the project is kept in the file 'BreakHis data interpretation', a PDF file (A docx version is available as well).

<p align="center">
  <img src="images/breast cancer classes.png" alt="if the following image didnt show then this text should be seen" width="700">
</p>

The Area-Under-Curve (AUC) per frozen model can be seen in the following graph:

<p align="center">
  <img src="images/AUC per frozen model.png" alt="if the following image didnt show then this text should be seen" width="700">
</p>

Which can also be displayed in a table:

<img width="629" height="227" alt="image" src="https://github.com/user-attachments/assets/810d68cc-aba2-4fb2-b0c6-efe40aafc325" />


A lot of data analysis was done on the first 5 models benchmarked. For example, a Grad-CAM was used to analyze why certain models failed on specific tumor types (mentionned in paper):

<p align="center">
  <img src="images/grad-CAM.png" alt="if the following image didnt show then this text should be seen" width="700">
</p>
