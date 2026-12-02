## Hi, I'm Yeganeh 👋

Computer Science undergraduate at the **University of Tehran**
(GPA: 17.56/20; converted GPA: 3.59/4.00).

I'm interested in **Artificial Intelligence, Deep Learning,
Representation Learning, and Transformer Architectures**, particularly
efficient fine-tuning, model interpretability, and applications of AI
to medical and biological data.

I enjoy understanding machine learning algorithms from first principles
and conducting careful, tested, and reproducible experiments.

### 🔬 Selected Projects

- **[Protein Subcellular Localization with ESM-2 & LoRA](https://github.com/YeganehGhaderi/protein-localization-esm2)**:
  Benchmarked k-mer + XGBoost, a custom 1D CNN, frozen ESM-2
  embeddings, and LoRA fine-tuning on DeepLoc 1.0
  (13,858 proteins, 10 compartments).
  The LoRA model achieved **76.5% test accuracy and 0.615 Macro-F1**
  across three training seeds, with only 310,986 trainable parameters
  (~0.9% of the nominal backbone size).
  Includes terminal-masking ablation, per-class error analysis,
  exploratory attention profiling, 12 unit tests, and GitHub Actions CI.

- **[NumPy Autograd Engine](https://github.com/YeganehGhaderi/numpy-autograd)**:
  A tensor-level reverse-mode automatic differentiation engine and
  neural-network library implemented in pure NumPy.
  Supports broadcasting-aware gradients, numerically stable fused
  losses, Linear layers, Dropout, SGD, Momentum, and Adam.
  Verified against PyTorch and finite differences with 75 tests and CI.
  Training losses agree with PyTorch to within 4.4 × 10⁻¹⁶ over
  500 steps in float64. Achieved **89.01% test accuracy on Fashion-MNIST**
  (PyTorch: 88.66%; softmax baseline: 83.47%).

- **[DermaMNIST Transfer Learning Study](https://github.com/YeganehGhaderi/dermamnist-transfer-study)**:
  Investigated ImageNet pretraining on highly imbalanced skin-lesion
  classification by comparing a custom CNN, ResNet-18 from scratch,
  and pretrained ResNet-18.
  The pretrained model achieved **0.692 ± 0.003 test Macro-F1**
  (vs. 0.520 from scratch and 0.436 for the CNN).
  Includes class-imbalance experiments, augmentation ablation,
  data-efficiency analysis, Grad-CAM sanity checks, and temperature
  scaling that reduced test ECE from 0.121 to 0.018.
  Documents melanoma recall and lesion-level data leakage limitations.
  Includes 37 unit tests and CI.

- **[Traffic Severity Prediction](https://github.com/YeganehGhaderi/traffic-severity-prediction)**:
  Data Mining course project on 100,000 highly imbalanced traffic
  incident reports across four classes.
  Built a leakage-aware preprocessing pipeline with custom scikit-learn
  transformers, feature engineering, SMOTE, and model evaluation.
  The team reduced 35 candidate features to 25 and evaluated
  972 XGBoost configurations.
  XGBoost achieved **84.4% test accuracy and 0.577 Macro-F1**
  (vs. 0.478 for the linear baseline).
  Includes SHAP-based model interpretation.

### 🧩 Other Projects

- **[x86-64 To-Do Tracker](https://github.com/YeganehGhaderi/x86-64-todo-tracker)**:
  A command-line task management application written in NASM assembly
  using raw Linux system calls.

### 📚 Currently Studying

Artificial Intelligence · Machine Learning · Theory of Computation

### 🛠 Technical Skills

- **Programming:** Python · C · C++ · x86-64 Assembly
- **Machine Learning & Deep Learning:** PyTorch · NumPy · scikit-learn · XGBoost · Hugging Face Transformers · PEFT · LoRA · imbalanced-learn
- **Model Evaluation & Interpretability:** Ablation Studies · SHAP · Grad-CAM · Model Calibration
- **Scientific Computing & Data Analysis:** pandas · SciPy · Matplotlib · seaborn
- **Software Engineering:** Git · GitHub Actions · pytest · Linux · Jupyter · LaTeX

### 📫 Contact

[Email](mailto:Yeganeh.Ghaderi84@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/yeganeh-ghaderi)
