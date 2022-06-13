## Deployment on Gradient
### Gettings started
The simplest way to start using the segmentation and the classifier is to use it on Paperspace [Gradient](https://console.paperspace.com) that offers free GPU resources with a timeout of 6 hours. We have created an account on Gradient for our client to use. Just log in with the credentials we have shared with you, open the project 'SweetpotatoClassification' and the notebook 'Sweetpotato classification notebook container with data'. It will now display the notebook's page, where you can choose 'start' to start a notebook instance. Wait until the status of the notebook has changed to "Running". Note that you may get some error message in a pop-up box at the bottom of the page, e.g., when there is no free GPU resource available. If there is no free GPU available, you usually have to wait only for some minutes, and try again, although at other times the notebook may refuse to start for that or an unknown reason for up to hours.

### JupyterLab
Once the notebook is in a running state, on the left-hand side on the page there is a ribbon, at the bottom of which there is the orange circle-like logo of JupyterLab. Click on it, and JupyterLab opens up in your browser. On the left-hand side sidebar you see the file contents of the notebook container. There are all the code files in their appropriate directory structure, plus the data in the 'data' sub-directory. The data contains, e.g., the segmented plants and leaves. If you want to upload more data, zip them on your local machine and drag and drop to the left-hand side sidebar. An upload progress bar should appear at the bottom of the JupyterLab window. Once the uploading is done, you can open a terminal either from the Launcher tab or from File->New->Terminal and do 'unzip package_with_more_data.zip -d /notebooks/data'. Note that there is only 5 GB of (persistent) space reserved for the user's data. 

### About disk space
If you exceed the 5 GB limit, you will start getting error messages about having run out of space and unable to run your scripts, but you can then simply free up space to rectify the situation. You can do 'df -h' to see how much space there is available in the /notebooks partition. But if the notebook instance shuts down while you have exceeded the space and didn't yet have a chance to free up some space, you may not be able to start the instance again to clean up the space. So better always be careful with the disk space usage. If your uploaded zip package is several gigabytes, it's better to move the package elsewhere from the notebooks partition right after the uploading has completed (so that the zip package won't take up any of your 5 GB quota) by, e.g., 'mv package_with_more_data.zip ~/' and then unzip it by 'unzip ~/package_with_more_data.zip -d /notebooks/data', and finally delete the zip package by 'rm ~/package_with_more_data.zip'. Individual files you don't need to zip before uploading, just drag and drop them directly.

### Setting up and executing
If there have been changes (or you suspect there may have been changes) in the Github repository of this project, open a terminal in JupyterLab and run 'git pull' while in /notebooks directory. It will update the code (the contents of the repository), but won't touch the data at all. Even when you stop the notebook instance, all the files you have uploaded or updated with git pull in your 5 GB persistent notebook partition will persist and thus you can continue from where you left off when you start the notebook instance again. BUT: there are a few dependencies that you must install every time you start the notebook instance again, because the environment with all the dependencies is not located in the persistent partition (probably not worth your while trying to install a venv with all the dependencies in the persistent partition to remedy this; we have tried and failed to get it working). For getting the dependencies installed, open the included FOR_QUICKSTART_ON_GRADIENT_RUN_ME.ipynb notebook in JupyterLab. The first cell is the one installing the dependencies, and it only takes a minute or so. The remaining cells are templates for you to run the scripts with your desired command line arguments: just add in the argument handles (-{letter(s)} or --{word(s)}) and the parameter values you want to give them.

### Connecting a local IDE with Gradient
If you want to hook up Visual Studio Code (or some other IDE) with Gradient to use an interactive window session that sends the code in your IDE to Gradient to be executed using a GPU, first copy the URL of the JupyterLab window, e.g., https://nvokxgwxsy.clg07azjl.paperspacegradient.com. Then in JupyterLab, open a terminal and key in 'env'. In the list printed on the terminal, find the entry JUPYTER_TOKEN=*********************************** and copy the about 30-character token, only the value not the key. In your IDE you need to open a connection to a remote Jupyter server and then paste https://nvokxgwxsy.clg07azjl.paperspacegradient.com/?token=*********************************** as the URI of the server, where *** is the token's value. Now when you open an interactive window (or notebook) on your IDE (on VS Code you may need to do a 'reload' from Command Palette to get it connect to the remote) you should get it starting a session showing a kernel 'Python 3 (ipykernel)'. Now all the code you key in or send from the editor to the interactive window should interrogate the remote Jupyter server on Gradient. You can test running torch.cuda.is_available() and should get True as a sign that the kernel has a GPU available.

## Deployment on local computer

### Setup

First and foremost, install the latest version of Python 3, e.g. from [here](https://www.python.org/downloads/)

Clone the git repository to your local computer with `git clone https://github.com/Jakoviz/Infected-sweetpotato-classification.git && cd Infected-sweetpotato-classification`

### site-packages

1. Create a virtual environment named venv with `python3 -m venv venv`
2. Active virtual environment with `source venv/bin/activate`
3. Install requirements from requirements.txt with `pip3 install -r requirements.txt`
4. After installing a new site-package, update the `requirements.txt` by running `pip3 freeze > requirements.txt`

### local environment variables

1. Create file `.env` on the folder root (`.env`-files are gitignored)
2. Add the following content to the file and fill out the path:

```bash
DATA_FOLDER_PATH="/path/to/the/data"
```

`DATA_FOLDER_PATH` is the path to your `data` folder. Each image path is then relative to the `DATA_FOLDER`, something like `DATA_FOLDER_PATH + "Data/Trial_01/Dataset_01/...`

During the project, we had a folder called `data`, which had all image data, csv-files, and saved models, in the project root on our local devices (`data/` is in .gitignore). We suggest the same format, i.e., creating a folder called `data` in the cloned repository and setting that as the `DATA_FOLDER_PATH`, e.g.

```bash
DATA_FOLDER_PATH="/home/username/Infected-sweetpotato-classification/data"
```

This way all files generated when running our scripts will be saved in the same place with the project files.

