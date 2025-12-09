# Fashion MNIST Neural Network Classification

## 📌 Project Overview
This project builds and fine-tunes a neural network to classify images of clothing from the **Fashion MNIST dataset**. The dataset consists of 70,000 grayscale images in 10 categories. The primary focus of this project is to improve model generalization and prevent overfitting using techniques like **Dropout** and hyperparameter tuning.

## 📊 Dataset
- **Source**: Fashion MNIST (provided by TensorFlow/Keras)
- **Size**: 70,000 images (60,000 training, 10,000 testing)
- **Image Size**: 28x28 grayscale
- **Categories**: T-shirt/top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle boot.


## 🧠 Model & Methodology
The project explores different architectures to find the best balance between complexity and performance:
1.  **Baseline Model**: Initial dense neural network.
2.  **Overfitting Analysis**: Experimented with adding layers and training for longer epochs to observe overfitting.
3.  **Regularization**: Implemented **Dropout** layers to randomly turn off neurons during training, preventing the model from relying too heavily on specific features.
4.  **Optimization**: Tuned the number of training rounds (epochs) to find the "sweet spot" where validation loss is minimized.

## 📈 Results
- The final model successfully avoids common overfitting pitfalls.
- Using **fewer training rounds combined with Dropout** yielded the best generalization performance on new data.
- **Metric**: Accuracy was used as the primary measure of success since the classes are balanced.

## 🚀 How to Run
1.  Clone the repository.
2.  Install dependencies:
    ```bash
    pip install tensorflow pandas numpy matplotlib scikit-learn
    ```
3.  Open the notebook `minist_fashion.ipynb` in Jupyter Notebook or Google Colab.
4.  Run all cells to train the model and see predictions.
