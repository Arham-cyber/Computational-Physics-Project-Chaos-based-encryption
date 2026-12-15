These are the general instructions for setting up your environmnent for this project. **I would recommend reading Meeting_1.md before reading this**
---

# 1. Setting Up Git and GitHub

Git is a version control system that allows us to track changes in our code. GitHub allows us to store and manage our code online.

Each student is expected to create and maintain their **own GitHub repository** for this project.

### Step 1: Create a GitHub account

If you don't already have one, create an account at:

https://github.com/

### Step 2: Install Git

Download and install Git from:

https://git-scm.com/downloads

- **Windows:** Download and run the Windows installer.
- **macOS:** You can install Git using Xcode Command Line Tools (`xcode-select --install`) or Homebrew (`brew install git`).
- **Linux:** Install Git using your distribution's package manager. For Ubuntu/Debian:

```bash
sudo apt install git
```

You can use the default installation settings.

### Step 3: Configure Git

Open Git Bash, Command Prompt, PowerShell, or your terminal and enter:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Use the name and email associated with your GitHub account.

### Step 4: Create your own repository

1. Log in to GitHub.
2. Click the **+** button in the top-right corner.
3. Select **New repository**.
4. Give your repository a suitable name.
5. Select **Python** in the `.gitignore` dropdown (so that the venv doesn't get added to the repo).
6. Click **Create repository**.

### Step 5: Connect your local project folder to GitHub

Open your terminal and navigate to the folder where you want to keep your project.

```bash
cd path/to/your/project
```

Initialise Git:

```bash
git init
```

Rename your branch to `main`:

```bash
git branch -M main
```

Connect your local folder to the repository you just created.

Copy the HTTPS URL of your GitHub repository and execute:

```bash
git remote add origin YOUR_REPOSITORY_URL
```

For example:

```bash
git remote add origin https://github.com/username/Numerical-Chaos.git
```

### Step 6: Upload your files to GitHub

```bash
git add .
git commit -m "Initial commit"
git push -u origin main
```

Your local project folder is now connected to your GitHub repository!

### Step 7: Basic Git commands

You will frequently use the following commands:

| Command | Purpose |
|---|---|
| `git status` | Check which files have changed |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Save a snapshot of your changes |
| `git push` | Upload your commits to GitHub |
| `git pull` | Download the latest changes from GitHub |
| `git log` | View previous commits |

**A typical workflow:**

Whenever you make significant changes to your code:

```bash
git add .
git commit -m "Describe your changes"
git push
```

Before starting work, it is good practice to run:

```bash
git pull
```

This ensures that you have the latest version of your own repository.

### Learn Git

What is mentioned above is more than enough for this project but if you want to learn about git more then you can have a look at the following video:

https://www.youtube.com/watch?v=8JJ101D3knE

---

# 2. Setting Up Python and Jupyter Notebooks

We will primarily use Python and Jupyter Notebooks for our computational work.

There are three ways to set up your working environment:

1. Google Colab (Easiest)
2. Anaconda
3. Virtual Environments (Recommended)

Google Colabs is the easiest to set up but I would not recommend it because you will need an internet connection and using git is less convenient. Virtual Environments will require some setup but once you know how to use them, they will be eternally useful.

## Method 1: Google Colab (Easiest)

Google Colab allows you to write and execute Python code directly in your browser. You do not need to install Python or configure a local environment.

### Steps

1. Open https://colab.research.google.com/
2. Sign in using your Google account.
3. Click on **New Notebook**.
4. You can now write and execute Python code.

### Saving your work

You can save your notebooks directly to Google Drive.

If you want to maintain your own GitHub repository:

1. Create your own repository on GitHub (following Section 1).
2. In Colab, use the File menu to download your notebook as an `.ipynb` file.
3. Upload that notebook to your own GitHub repository.

---

## Method 2: Anaconda

Anaconda is a Python distribution that comes with tools for scientific computing, including Jupyter Notebook. It contains many other things except for Jupyter notebooks but it works online and is a simple install, use this if you can't set up virtual environments.

### Step 1: Download Anaconda

Visit:

https://www.anaconda.com/download

Download and install Anaconda for your operating system.

### Step 2: Open Anaconda Navigator

After installation:

1. Open Anaconda Navigator.
2. Find Jupyter Notebook.
3. Click **Launch**.

This will open Jupyter Notebook in your browser.

### Step 3: Open your project folder

Navigate to your project directory using the Jupyter file browser.

You can create new notebooks or open existing ones.

### Step 4: Install additional libraries (if required)

Open Anaconda Prompt on Windows or a terminal on Linux/macOS and execute:

```bash
conda install numpy matplotlib
```

You should now be ready to work with Python notebooks.

---

## Method 3: Python Virtual Environment

This method uses Python's built-in virtual environment functionality.

A virtual environment creates an isolated Python environment for a particular project. This prevents dependencies from different projects from interfering with one another.

### Step 1: Install Python

Download Python from:

https://www.python.org/downloads/

- **Windows:** During installation, make sure to select **Add Python to PATH**.
- **macOS:** Install Python using the official installer or Homebrew.
- **Linux:** Python is often already installed. If not, install Python and its venv package using your distribution's package manager. For Ubuntu/Debian:

```bash
sudo apt install python3 python3-venv python3-pip
```

Verify the installation:

**Windows:**

```bash
python --version
```

**Linux/macOS:**

```bash
python3 --version
```

### Step 2: Create your project folder

Create a folder for your project and open Command Prompt, PowerShell, or Terminal inside it.

```bash
mkdir Numerical-Chaos
cd Numerical-Chaos
```

### Step 3: Create a virtual environment

**Windows:**

```bash
python -m venv .venv
```

**Linux/macOS:**

```bash
python3 -m venv .venv
```

This creates a hidden folder called `.venv` inside your project directory.

### Step 4: Activate the virtual environment

**Windows Command Prompt:**

```bash
.venv\Scripts\activate
```

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution, you may need to allow scripts for your current user:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Linux/macOS:**

```bash
source .venv/bin/activate
```

You should now see `(.venv)` at the beginning of your terminal prompt.

### Step 5: Install the required libraries

```bash
python -m pip install --upgrade pip
pip install notebook ipykernel numpy matplotlib
```
(you don't need to install notebook if you intend to work in vscode with the jupyter extension (you can look up/ask AI how to set up VS code for this))
### Step 6: Launch Jupyter Notebook

```bash
jupyter notebook
```

Jupyter Notebook will open in your browser.

You can now create and run Python notebooks inside your project folder.

### Important

Whenever you return to the project:

1. Open a terminal in the project directory.
2. Activate the virtual environment.
3. Run `jupyter notebook`.

To deactivate the environment when you finish:

```bash
deactivate
```

Remember that your `.venv` folder should not be uploaded to GitHub. It is excluded using `.gitignore`.

---

# 3. Learning Python

If you are new to Python or need to revise the basics, use the following resource:

https://www.w3schools.com/python/default.asp

The link has a lot of material that is not needed for this project, you only need to learn upto modules, you can skip iterators and match statments. Don't worry if you don't remember it all, as long as you have at least a sense of what is going on then you can always look up the syntax. Afterwards you can look at the Numpy, Matplotliba and pandas sections as well however those aren't necessary for now.

---

# 4. General Instructions

1. Maintain your own GitHub repository throughout the project.
2. Keep your code organised.
3. Add comments wherever necessary to explain your code.
4. Do not upload virtual environments, unnecessary generated files, or large datasets without checking first.

**Happy coding!**