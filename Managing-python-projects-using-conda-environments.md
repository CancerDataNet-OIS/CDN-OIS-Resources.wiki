### Introduction

We use conda environments to manage projects that have different python versions and packages installed. Here you will learn how to replicate an existing environment on your local machine so you can contribute to the project, how to setup a new project from scratch and how to export your environment for others to replicate.

### Create a conda environment based on existing yml file

```console
conda env create -f [environment-name].yml
```

### Create a new conda environment 

```console
conda create -n [environment-name] python=3.9
```

Install ipykernel:
```console
conda activate [environment-name]
pip install ipykernel
python -m ipykernel install --user --name [environment-name] --display-name "[display-name]"
```
(optional)
```console
conda install -c conda-forge jupyterlab
```

You can test it in your browser (optional):
```console
jupyter-lab
```

Create a project structure from template 

1. Open Anaconda Powershell Prompt (miniconda3)
1. Go to the parent folder where you want to store your project (use cd 'full_path_copied_from_WE')
1. Run cookiecutter which will create a project template 

```console
cookiecutter -c v1 https://github.com/drivendata/cookiecutter-data-science
```
**Note: if necessary install cookiecutter in your conda env before creating the folder structure:**
```console
conda activate [environment-name]
pip install cookiecutter
```
Optional: Synchronize your folder with GitHub


### Export environment file

```console
activate <environment-name>
conda env export > [environment-name].yml
```

### convert .ipynb to .py file
```console
pip install nbconvert
jupyter nbconvert --to script my_notebook.ipynb
```

### Create .exe

```console
pip install pyinstaller
pip install auto-py-to-exe
auto-py-to-exe
```
In the auto-py-to-exe GUI you can choose the file you want to pack into an exe as well as several options including an icon (must be an .ico file)