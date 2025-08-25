# Python Environment Setup Guide for Machine Learning

A complete guide for junior developers to install Python and set up an environment for machine learning development, including Jupyter notebooks.

## Table of Contents

1. [Installing Python](#installing-python)
2. [Setting Up a Virtual Environment](#setting-up-a-virtual-environment)
3. [Installing Essential ML Libraries](#installing-essential-ml-libraries)
4. [Setting Up VS Code for Python Development](#setting-up-vs-code-for-python-development)
5. [Working with Jupyter Notebooks in VS Code](#working-with-jupyter-notebooks-in-vs-code)
6. [Running Python Files and Notebook Cells](#running-python-files-and-notebook-cells)
7. [Troubleshooting](#troubleshooting)

## Installing Python

### Option 1: Using Homebrew (Recommended for macOS)

1. **Install Homebrew** (if not already installed):

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. **Install Python**:

   ```bash
   brew install python
   ```

3. **Verify installation**:

   ```bash
   python3 --version
   pip3 --version
   ```

### Option 2: Download from Python.org

1. Go to [python.org/downloads](https://python.org/downloads)
2. Download the latest Python 3.x version (3.9 or higher recommended)
3. Run the installer and follow the setup wizard
4. **Important**: Check "Add Python to PATH" during installation

### Option 3: Using Anaconda (Alternative)

1. Download Anaconda from [anaconda.com](https://www.anaconda.com/products/distribution)
2. Install following the installer instructions
3. Anaconda includes Python, conda package manager, and many pre-installed libraries

## Setting Up a Virtual Environment

Virtual environments isolate your project dependencies and prevent conflicts between different projects.

### Using venv (Built-in)

1. **Create a virtual environment**:

   ```bash
   python3 -m venv ml_env
   ```

2. **Activate the environment**:
   - **macOS/Linux**:

     ```bash
     source ml_env/bin/activate
     ```

   - **Windows**:

     ```bash
     ml_env\Scripts\activate
     ```

3. **Verify activation** (you should see `(ml_env)` in your terminal prompt):

   ```bash
   which python
   ```

4. **Deactivate when done** (optional):

   ```bash
   deactivate
   ```

### Using conda (if using Anaconda)

1. **Create environment**:

   ```bash
   conda create -n ml_env python=3.10
   ```

2. **Activate environment**:

   ```bash
   conda activate ml_env
   ```

## Installing Essential ML Libraries

With your virtual environment activated, install the core machine learning libraries:

### Core Data Science Stack

```bash
pip install numpy pandas matplotlib seaborn
```

### Machine Learning Libraries

```bash
pip install scikit-learn
```

### Deep Learning (choose one or both)

```bash
# TensorFlow
pip install tensorflow

# PyTorch
pip install torch torchvision torchaudio
```

### Core Dependencies for VS Code

```bash
pip install ipykernel
```

### Additional Useful Libraries

```bash
pip install plotly bokeh requests beautifulsoup4 openpyxl
```

### Install Everything at Once

Alternatively, create a `requirements.txt` file with all dependencies:

```text
numpy>=1.21.0
pandas>=1.3.0
matplotlib>=3.4.0
seaborn>=0.11.0
scikit-learn>=1.0.0
tensorflow>=2.8.0
ipykernel>=6.0.0
plotly>=5.0.0
requests>=2.25.0
openpyxl>=3.0.0
```

Then install with:

```bash
pip install -r requirements.txt
```

## Setting Up VS Code for Python Development

### Install VS Code

1. **Download VS Code**:
   - Go to [code.visualstudio.com](https://code.visualstudio.com/)
   - Download the version for your operating system
   - Install following the setup wizard

### Install Essential Extensions

1. **Python Extension Pack** (Required):
   - Open VS Code
   - Press `Ctrl+Shift+X` (Windows/Linux) or `Cmd+Shift+X` (macOS) to open Extensions
   - Search for "Python Extension Pack"
   - Click "Install" on the Microsoft Python Extension Pack
   - This includes:
     - Python
     - Pylance (IntelliSense)
     - Python Debugger

2. **Jupyter Extension** (Required for .ipynb files):
   - Search for "Jupyter" in Extensions
   - Install the "Jupyter" extension by Microsoft
   - This enables .ipynb file support in VS Code

### Configure Python Environment in VS Code

1. **Open Command Palette**:
   - Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS)

2. **Select Python Interpreter**:
   - Type "Python: Select Interpreter"
   - Choose your virtual environment from the list
   - It should show the path to your `ml_env` environment
   - Example: `./ml_env/bin/python` or `./ml_env/Scripts/python.exe`

3. **Verify Setup**:
   - Look at the bottom-left of VS Code status bar
   - You should see your Python version and environment name

## Working with Jupyter Notebooks in VS Code

### Creating a New Notebook

1. **Create New Notebook**:
   - Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS)
   - Type "Jupyter: Create New Blank Notebook"
   - Or create a new file with `.ipynb` extension

2. **Select Kernel**:
   - When you open a notebook, VS Code will prompt you to select a kernel
   - Choose your virtual environment (`ml_env`)
   - Or click the kernel selector in the top-right of the notebook

### Understanding the VS Code Notebook Interface

1. **Cell Types**:
   - **Code cells**: For Python code (default)
   - **Markdown cells**: For documentation and notes

2. **Cell Controls**:
   - **Run button**: ▶️ appears when you hover over a cell
   - **Add cell buttons**: + Code and + Markdown buttons between cells
   - **Cell toolbar**: Appears when cell is selected (move up/down, delete)

3. **Notebook Toolbar**:
   - **Run All**: Executes all cells in order
   - **Clear All Outputs**: Removes all cell outputs
   - **Restart Kernel**: Restarts Python interpreter
   - **Variables**: Shows current variables and their values

## Running Python Files and Notebook Cells

### Running Notebook Cells

1. **Run Single Cell**:
   - Click the ▶️ run button next to the cell
   - Or press `Shift+Enter` to run and move to next cell
   - Or press `Ctrl+Enter` to run and stay in current cell

2. **Run Multiple Cells**:
   - Select multiple cells (hold Shift and click)
   - Press `Shift+Enter` to run all selected cells
   - Use "Run All" button to execute entire notebook

3. **Add New Cells**:
   - Press `Alt+Enter` to run current cell and create new cell below
   - Use + Code or + Markdown buttons
   - Press `A` (above) or `B` (below) in command mode

### Running Regular Python Files

1. **Run Entire File**:
   - Press `F5` or `Ctrl+F5`
   - Right-click in editor → "Run Python File in Terminal"

2. **Run Selected Code**:
   - Select code lines
   - Press `Shift+Enter` to run selection in terminal
   - Or right-click → "Run Selection/Line in Python Terminal"

### Interactive Development

1. **Python Interactive Window**:
   - Add `# %%` comments to create code cells in .py files
   - Click "Run Cell" that appears above each cell
   - This creates an interactive experience similar to notebooks

2. **Debug Mode**:
   - Set breakpoints by clicking left margin
   - Press `F5` to start debugging
   - Use debug controls to step through code

### Test Your Setup

Create a new notebook and add this code to test everything works:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import sklearn

print("All libraries imported successfully!")
print(f"NumPy version: {np.__version__}")
print(f"Pandas version: {pd.__version__}")
print(f"Scikit-learn version: {sklearn.__version__}")

# Test plotting
import matplotlib.pyplot as plt
plt.plot([1, 2, 3, 4], [1, 4, 2, 3])
plt.title("Test Plot")
plt.show()
```

## Troubleshooting

### Common Issues and Solutions

#### "python command not found"

- **macOS/Linux**: Use `python3` instead of `python`
- **Windows**: Ensure Python was added to PATH during installation

#### "pip command not found"

- **macOS/Linux**: Use `pip3` instead of `pip`
- Reinstall Python ensuring pip is included

#### Virtual environment not activating

- Ensure you're in the correct directory
- Check the activation command for your OS
- Verify the virtual environment was created successfully

#### VS Code can't find your Python environment

- Press `Ctrl+Shift+P` / `Cmd+Shift+P` → "Python: Select Interpreter"
- Manually browse to your virtual environment's Python executable
- Restart VS Code if the environment still doesn't appear

#### Notebook cells won't run in VS Code

- Ensure the Jupyter extension is installed
- Check that the correct kernel is selected (top-right of notebook)
- Try restarting the kernel: `Ctrl+Shift+P` → "Jupyter: Restart Kernel"
- Verify your virtual environment is activated and has ipykernel installed

#### Import errors in VS Code notebooks

- Ensure your virtual environment is selected as the Python interpreter
- Verify the correct kernel is selected in the notebook
- Restart the kernel and try running cells again
- Check that packages are installed in the correct environment

### Useful Commands for Environment Management

```bash
# List installed packages
pip list

# Export current environment
pip freeze > requirements.txt

# Create environment from requirements
pip install -r requirements.txt

# Update a package
pip install --upgrade package_name

# Remove a package
pip uninstall package_name
```

## Next Steps

Once your VS Code environment is set up:

1. **Practice with sample notebooks**: Download .ipynb files from Kaggle and open them in VS Code
2. **Explore datasets**: Use pandas to load and explore data in VS Code notebooks
3. **Build your first ML model**: Follow scikit-learn tutorials using VS Code notebooks
4. **Learn VS Code shortcuts**: Master cell execution and navigation shortcuts
5. **Join communities**: Stack Overflow, Reddit r/MachineLearning, Discord servers

### Useful VS Code Shortcuts for Notebooks

- `Shift+Enter`: Run cell and move to next
- `Ctrl+Enter`: Run cell and stay
- `Alt+Enter`: Run cell and insert new cell below
- `A`: Insert cell above (in command mode)
- `B`: Insert cell below (in command mode)
- `DD`: Delete selected cell (in command mode)
- `M`: Change cell to markdown (in command mode)
- `Y`: Change cell to code (in command mode)
- `Ctrl+Shift+P`: Open command palette

## Additional Resources

- [Python Official Documentation](https://docs.python.org/3/)
- [VS Code Python Documentation](https://code.visualstudio.com/docs/python/python-tutorial)
- [VS Code Jupyter Notebooks Guide](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Scikit-learn Tutorials](https://scikit-learn.org/stable/tutorial/)
- [Kaggle Learn](https://www.kaggle.com/learn) - Free micro-courses
- [VS Code Keyboard Shortcuts](https://code.visualstudio.com/docs/getstarted/keybindings)

---

Happy coding! 🐍🤖
