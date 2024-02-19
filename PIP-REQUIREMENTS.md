# Install pipreqs

Pipreqs is a python extension that scans all of the .py files in your directory and creates a ```requirements.txt``` file containing all of the necessary imports used in the project. 

## Install:
In a new terminal in your desired directory run:
```
pip3 install pipreqs
```


## Creating ```requirements.txt```:
In the proper directory run the following command to produce a .txt file containing all necessary packages:
```
pipreqs [--force]
```
* note: you may have to add the optional ```--force``` flag if ```requirements.txt``` already exists. This will override the current file with updated information.


## Importing libraries with ```requirements.txt```:
Run the following command to install all of the libraries used in your python projects:
```
pip3 install -r requirements.txt
```
