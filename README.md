This project presents a deep learning–based fine-grained image classification system for identifying different varieties of basmati rice, supporting precision agriculture applications. A custom dataset of 3,210 RGB images is used, covering ten distinct basmati rice varieties along with an additional “Unknown” class to handle real-world inputs that may not belong to predefined categories.

The model is built using EfficientNet-B3 as the backbone architecture, leveraging transfer learning to extract high-level visual features. A customized classification head is implemented to enhance the model’s ability to distinguish subtle differences in texture, shape, and structure among visually similar rice grains.

To improve performance and generalization, techniques such as data augmentation, class balancing, and regularization are applied during training. The model achieves an overall accuracy of 90.65%, demonstrating strong classification capability across most categories.

This work highlights the effectiveness of deep learning in agricultural image analytics, enabling automated crop quality assessment, reducing manual effort, and supporting better decision-making in precision farming systems.
