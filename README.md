Penguin Species Classification using TensorFlow
This repository contains a Python implementation of a Deep Learning model to classify penguin species based on their physical characteristics. Using the Palmer Penguins dataset, the project demonstrates data preprocessing pipelines, categorical encoding, and a multi-layer perceptron built with TensorFlow/Keras.

📊 Dataset-

The project uses the penguins dataset from the seaborn library. It includes measurements for three penguin species:
• Species: Adelie, Chinstrap, and Gentoo.
• Features: Island, Bill Length (mm), Bill Depth (mm), Flipper Length (mm), Body Mass (g), and Sex.

🛠️ Tech Stack-

• Language: Python
• Libraries: * Data Handling: pandas, numpy
• Visualization: seaborn, matplotlib
• Preprocessing: scikit-learn (Pipelines, ColumnTransformer, OneHotEncoder, StandardScaler)
• Deep Learning: TensorFlow / Keras

🚀 Model Architecture-

The model is a Sequential Neural Network designed for multiclass classification:
1. Input Layer: Automatically scaled to the number of preprocessed features.
2. Dense Layer (6 units): ReLU activation.
3. Dropout (0.3): Added for regularization to prevent overfitting.
4. Dense Layer (2 units): ReLU activation.
5. Output Layer (3 units): Softmax activation (for the 3 species classes).
Compiler Settings:
• Optimizer: Adam
• Loss Function: sparse_categorical_crossentropy
• Early Stopping: Monitored val_loss with a patience of 20 epochs to ensure the best model weights are retained.

📈 Performance-

The model achieves high precision in classifying the species:
Accuracy: 98.25%
