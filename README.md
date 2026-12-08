# ML-Lab

Machine Learning (ML) Lab programs (An Integrated lab component in the CSE-3148 course at MIT, Manipal), implemented using Python and Jupyter Notebooks.

## Abstract Syllabus:

Implement numerical computations using NumPy; Perform data analysis, visualization and preprocessing using Python; Implement regression algorithms, cost functions and optimization techniques; Implement classification algorithms including Naïve Bayes, K-Nearest Neighbour and Decision Trees; Implement unsupervised learning using K-Means clustering.

---

## Topics

[Lab-1](./Lab1) : Introduction to NumPy, Multidimensional Arrays and Matrix Operations

[Lab-2](./Lab2) : Data Analysis and Visualization using Matplotlib, SciPy and Pandas

[Lab-3](./Lab3) : Data Preprocessing and Simple Linear Regression

[Lab-4](./Lab4) : Polynomial Regression, Multiple Linear Regression and Model Evaluation Metrics

[Lab-5](./Lab5) : Logistic Regression and Stochastic Gradient Descent (SGD)

[Lab-6](./Lab6) : Cost Functions

[Lab-7](./Lab7) : Naïve Bayes Classifier

[Lab-8](./Lab8) : K-Nearest Neighbour (K-NN) and ID3 Decision Tree

[Lab-9](./Lab9) : Decision Trees using C4.5 and CART Algorithms

[Lab-10](./Lab10) : Data Clustering using K-Means

---

## Repository Contents

Each lab folder contains:

- **Jupyter Notebook (.ipynb):** Python implementations of the lab exercises along with their outputs.
- **Notebook PDF (.pdf):** PDF version of the Jupyter Notebook for easy reference without executing the programs.
- **Lab Manual (.pdf):** The respective week's lab manual containing theoretical concepts, examples, questions and additional exercises.

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/DhanunjayVemu/ML-Lab.git
cd ML-Lab
```

### 2. Install Required Tools and Libraries

**Install Python 3:**

Download and install Python from:

https://www.python.org/downloads/

Verify the installation:

```bash
python --version
pip --version
```

**Install Jupyter Notebook and the required Python libraries:**

```bash
pip install notebook numpy pandas matplotlib scipy scikit-learn seaborn
```

The following libraries are used throughout the lab:

| Library | Purpose |
|---|---|
| NumPy | Numerical computations and matrix operations |
| Pandas | Data manipulation, analysis and preprocessing |
| Matplotlib | Data visualization and plotting |
| SciPy | Scientific and statistical computations |
| Scikit-learn | Machine learning algorithms and model evaluation |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive execution of Python programs |

### 3. Running the Programs

**A. Using Jupyter Notebook**

Navigate to the repository directory and launch Jupyter Notebook:

```bash
jupyter notebook
```

- Open the respective lab folder.
- Open the `.ipynb` file.
- Select the Python kernel.
- Execute the cells sequentially using `Shift + Enter` or run all cells.

**B. Using Google Colab**

- Visit https://colab.research.google.com/
- Upload the respective `.ipynb` file or open it directly from GitHub.
- Upload the required datasets, if applicable.
- Execute the notebook cells.

**C. Using Visual Studio Code**

- Install the Python and Jupyter extensions in VS Code.
- Open the cloned repository in VS Code.
- Open the respective `.ipynb` file.
- Select the appropriate Python kernel and execute the cells.

### Notes

- The lab programs are implemented using Python 3.
- Some algorithms are implemented from scratch without using scikit-learn, as specified in the lab manual.
- Certain programs require external datasets in CSV format. Ensure that the required datasets are available and that their file paths are correctly specified before execution.
- Execute notebook cells sequentially to avoid dependency and variable initialization errors.
- The PDF versions of the notebooks can be viewed directly on GitHub without installing Python or Jupyter Notebook.
- The programs can be executed on Windows, Linux and macOS.