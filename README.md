# MNIST Digit Classification using PyTorch

A two-layer neural network built from scratch using PyTorch to classify handwritten digits (0–9) from the MNIST dataset.

The goal of this project was to understand the fundamentals of neural networks by manually implementing forward propagation, loss calculation, backpropagation and gradient descent instead of relying on high-level PyTorch abstractions.

## Results

**Test Accuracy: 95.16%**

The model was evaluated on 7,000 held-out images.

## Architecture

A simple fully connected neural network with one hidden layer.

```text
Input Layer       Hidden Layer       Output Layer
  784       →        10        →         10
                     ReLU              Softmax
```

- Input: 784 features (28 × 28 grayscale image)
- Hidden layer: 10 neurons
- Hidden activation: ReLU
- Output layer: 10 neurons (digits 0–9)
- Output activation: Softmax

## Implementation Details

The project covers the following concepts:

- **Data Preprocessing:** Normalizing pixel values to the range [0, 1].
- **Weight Initialization:** He initialization using random weights and zero biases.
- **Forward Propagation:** Computing activations through the network.
- **Activation Function:** ReLU for the hidden layer.
- **Output Probabilities:** Softmax for multiclass classification.
- **Loss Function:** Cross-entropy loss.
- **Backpropagation:** Computing gradients using `loss.backward()`.
- **Gradient Descent:** Manually updating weights and biases using the calculated gradients.

## Training Configuration

| Parameter | Value |
|---|---:|
| Training samples | 55,000 |
| Test samples | 5,000 |
| Input features | 784 |
| Hidden neurons | 10 |
| Output classes | 10 |
| Learning rate | 0.1 |
| Training iterations | 10,000 |
| Weight initialization | He initialization |
| Optimizer | Manual Gradient Descent |

## Technologies Used

- Python
- PyTorch
- NumPy (through array operations)
- Pandas
- Matplotlib

## Project Structure

```text
MNIST/
├── digit_torch.ipynb
├── mnist_train.csv
└── README.md
```

## How to Run

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   cd YOUR_REPOSITORY_NAME
   ```

2. Install dependencies:

   ```bash
   pip install torch pandas matplotlib jupyter
   ```

3. Make sure `mnist_train.csv` is available in the project directory.

4. Open the notebook:

   ```bash
   jupyter notebook digit_torch.ipynb
   ```

5. Run the notebook cells in order.

## What I Learned

Through this project, I developed a practical understanding of:

- How neural networks process input data.
- How weights and biases influence predictions.
- How gradients are calculated through backpropagation.
- How gradient descent minimizes the loss.
- How a trained model performs on unseen data.

## Future Improvements

- Experiment with different hidden-layer sizes.
- Compare different learning rates.
- Implement validation-based hyperparameter tuning.
- Analyze misclassified images.
- Experiment with deeper neural networks.

---

**Built as part of my journey into Machine Learning and Deep Learning.**
