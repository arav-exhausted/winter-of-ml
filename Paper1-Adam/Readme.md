# Reproducing Adam — Figure 2 (ICLR 2015)

**Paper:** Adam: A Method for Stochastic Optimization  
**Authors:** Diederik P. Kingma and Jimmy Ba  
**Conference:** ICLR 2015  
**Original Paper:** https://arxiv.org/abs/1412.6980

---

## 1. Claim Being Tested

The original paper demonstrates that Adam performs favourably against other stochastic optimization algorithms when training multilayer neural networks.

This reproduction focuses on Figure 2, which compares the convergence behaviour of different optimizers on MNIST using a multilayer neural network.

The primary claim being investigated is:

**Does Adam converge faster than AdaGrad, RMSProp, and SGD with Nesterov momentum when training the same neural network under comparable experimental conditions?**

The experiment will investigate both:
- Training with dropout regularization.
- Training without dropout (deterministic objective).

## 2. Experimental Setup: Paper vs Reproduction

The following table tracks the original experimental configuration against our implementation.

| Component | Original Paper | Our Reproduction |
|---|---|---|
| Dataset | MNIST | MNIST |
| Model | Fully connected MLP | Fully connected MLP |
| Input | 784 features | 784 features |
| Hidden layers | 2 | 2 |
| Hidden units | 1000 each | 1000 each |
| Activation | ReLU | ReLU |
| Minibatch size | 128 | 128 |
| Optimizers | Adam, AdaGrad, RMSProp, SGD with Nesterov, AdaDelta | Adam, AdaGrad, RMSProp, SGD with Nesterov |
| Dropout | With and without dropout | With and without dropout |
| Framework | Original implementation | PyTorch |
| Hardware | Original experimental environment | Local CPU |

**Note:** The reproduction follows the four optimizers specified in the reproduction challenge. AdaDelta, which also appears in the original paper's comparison, is outside the initial scope.

Any additional differences in preprocessing, regularization, hyperparameters, initialization, and training duration will be documented after inspecting the paper and completing the implementation.

## 3. Reproduction Methodology

### Phase 1: Understanding the Paper
- [ ] Read the original Adam paper.
- [ ] Understand the Adam update equations.
- [ ] Study Section 6.2.
- [ ] Understand both panels of Figure 2.
- [ ] Record the original experimental configurations.

### Phase 2: Implementing Optimizers From Scratch

Implement the following optimizers independently:

- [ ] Adam
- [ ] AdaGrad
- [ ] RMSProp
- [ ] SGD with Nesterov momentum

The initial implementation will be written independently using the mathematical descriptions in the paper and relevant algorithm definitions.

No existing optimizer implementations will be copied.

External implementations and references will only be consulted after the initial implementation, and any such references will be credited.

### Phase 3: Model and Dataset

- [ ] Load the locally downloaded MNIST dataset.
- [ ] Prepare and normalize the input images.
- [ ] Flatten images into 784-dimensional vectors.
- [ ] Implement the two-hidden-layer MLP.
- [ ] Use 1000 neurons per hidden layer with ReLU activation.
- [ ] Use a 10-class output layer.
- [ ] Ensure identical initial weights across optimizer comparisons.
- [ ] Configure minibatch training with a batch size of 128.

### Phase 4: Experiments

**Experiment A — Without Dropout**

- [ ] Train the MLP using all four optimizers.
- [ ] Record training loss against optimization iterations.
- [ ] Generate convergence curves.
- [ ] Compare the results with Figure 2(b).

**Experiment B — With Dropout**

- [ ] Introduce dropout regularization.
- [ ] Train the same MLP using all four optimizers.
- [ ] Record training loss against optimization iterations.
- [ ] Generate convergence curves.
- [ ] Compare the results with Figure 2(a).

### Phase 5: Analysis

- [ ] Compare optimizer convergence rates.
- [ ] Investigate differences between the original and reproduced curves.
- [ ] Analyze the effects of dropout.
- [ ] Document hyperparameter choices and their effects.
- [ ] Investigate unexpected training behaviour.

---

## 4. Original Paper vs Reproduced Results

This section will contain the original Figure 2 alongside the reproduced experimental plots.

| Original Paper | Our Reproduction |
|---|---|
| Figure 2(a): MLP with dropout | Reproduced dropout experiment |
| Figure 2(b): MLP without dropout | Reproduced deterministic experiment |

### Visual Comparison

**Original Figure 2**

[Original paper Figure 2 will be referenced here.]

**Reproduced Figure 2**

[Our generated convergence plots will be added here.]

### Observations

To be completed after running the experiments.

The comparison will focus on:
- Relative convergence speed.
- Training loss trends.
- Differences between optimizers.
- Effects of dropout.
- Differences in convergence behaviour.

---

## 5. What Didn't Match and Why?

Any mismatch between the reproduced results and the original paper will be documented here.

Potential factors to investigate:

- Differences in weight initialization.
- Dataset preprocessing and normalization.
- Learning rates and optimizer hyperparameters.
- Regularization and dropout configuration.
- Number of training iterations.
- Framework and numerical implementation differences.

Each observed mismatch will be accompanied by an explanation or an investigation of its possible cause.

Not matching the original curves exactly is acceptable; unexplained differences are not.

---

## 6. Implementation Issues and Debugging

This section will maintain a record of problems encountered during implementation.

For every significant issue, document:

- What went wrong?
- What caused the issue?
- How was it identified?
- How was it fixed?
- Did the fix affect the experimental results?

To be updated during implementation.

---

## 7. How to Run

### Requirements

- Python
- PyTorch
- NumPy
- Matplotlib
- Locally available MNIST dataset

### Installation

```bash
pip install -r requirements.txt
```

### Run Experiments

Execution commands and dataset configuration will be documented after implementation.

The final instructions will include how to run individual optimizer experiments and generate the comparison plots.

---

## 8. References and Acknowledgements

Kingma, D. P., & Ba, J. (2015). Adam: A Method for Stochastic Optimization. ICLR.

Original paper: https://arxiv.org/abs/1412.6980

Any external implementations, references, or resources consulted after the independent implementation will be credited here.