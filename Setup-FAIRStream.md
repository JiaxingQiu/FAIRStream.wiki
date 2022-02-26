## **Instructions for using FAIRStream with Google Colab (recommended if you don’t have GPU on your local machine)**
* Create a folder in your Google Drive folder for BSI. Download the FAIRStream code from Github (click the green code button and then download zip) and then upload it to your Google Drive BSI folder. Make sure that the folder is named FAIRStream. 
* Download the csv pool from the shared Google Drive folder and upload it to your BSI Google Drive folder. 
* Within the FAIRStream subfolder of your FAIRStream Google Drive folder, create a Jupyter notebook with Google Colab. 
* In the first line of your Jupyter notebook, cd to where your file is located (%cd /content/drive/MyDrive/BSI/FAIRStream/FAIRStream). If you haven’t previously mounted your Google Drive to Google Colab, you may need to do this before this step. 
* Import FAIRStream (and any other necessary modules). 
* Set your working directory to the location of the JSON files you are using (ex: "/content/drive/MyDrive/BSI/FAIRStream/FAIRStream/projects/case5")
* Unzip the csv pool. 
* Set your csv pool path to the filename of the unzipped csv pool. 


## **Steps to run FAIRStream on UVA Computer Science Portal [for UVA students only]**
### **Initial Setup**
Download the Repository:
* SSH into [mpp8gzx]@portal.cs.virgina.edu
* cd to wherever you would like to place the project
* Run: git clone git@github.com:UVA-CAMA/FAIRStream.git

**### Set up Anaconda: (DON’T DO THIS, DO ALTERNATIVE BELOW)**
* Run: module load anaconda3
* Upload tfbsi.yaml to your portal.cs.virgina.edu 
* (this YAML file can be found in the same GDrive folder as these instructions)
* Here is one way to transfer files over SSH 
* In the same folder as tfbsi.yaml, Run: conda env create -f tfbsi.yaml
* This might take a really long time, but hopefully less than 20 mins… if it takes much longer, then something is wrong. Contact me if you get stuck.
* Run: 
* python -m ipykernel install --user --name tfbsi --display-name "Python 3.7.10 (tfbsi)"

**### (Alternative) Set up venv:**
Run: module load python3
Upload requirements.txt to your cs portal
This file can be found in the BSI-Research drive under Zack’s folder
Run 
python3 -m venv tfbsi
Run 
source tfbsi/bin/activate
In the same folder as requirements.txt, run 
python3 -m pip install -r requirements.txt
python -m ipykernel install --user --name tfbsi --display-name "Python 3 (tfbsi_venv)"

**### Upload CSV Pool:**
* Navigate to the same folder where you placed FAIRStream 
* Ex: If you have ~/bsi/FAIRStream/FAIRStream you should navigate to ~/bsi
* Upload CSV Pool to this folder
* For large files, rsync is probably faster, but scp will work like before
* Run: unzip csv_pool.zip
* This will also take a while


Usage
* Setup for usage (do this every time you use FAIRStream):
* cd to the same folder that contains csv_pool/ and FAIRStream/
* Activate necessary modules: module load anaconda3 cudnn cuda-toolkit
* Run: conda activate tfbsi
* From this point, you can create a new project in the projects folder and begin using FAIRStream
* In order to import FAIRStream correctly, you may have to create your .py/.ipynb in the FAIRStream/FAIRStream/ folder, alongside with the existing tutorial projects

