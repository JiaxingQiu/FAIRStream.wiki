## **Steps to run FAIRStream on Google Colab**
* Create a folder in your Google Drive folder for your project. Download the FAIRStream code from Github (click the green code button and then download zip) and then upload it to your Google Drive project folder. Make sure that the FAIRStream folder you uploaded is named FAIRStream (not FAIRStream main). 
* Download the csv pool from the shared Google Drive folder and upload it to your Google Drive project folder. 
* Within the FAIRStream subfolder of your FAIRStream Google Drive folder, create a Jupyter notebook with Google Colab. 
* In the first line of your Jupyter notebook, cd to where your file is located (example: %cd /content/drive/MyDrive/BSI/FAIRStream/FAIRStream). If you haven’t previously mounted your Google Drive to Google Colab, you may need to do this before this step. 
* Import FAIRStream (and any other necessary modules). 
* Set your working directory to the location of the JSON files you are using (ex: "/content/drive/MyDrive/BSI/FAIRStream/FAIRStream/projects/case5")
* Unzip the csv pool. 
* Set your csv pool path to the filename of the unzipped csv pool. 


## **Steps to run FAIRStream on UVA Computer Science Portal [UVA students only]**
### **Initial Setup**
Download the Repository:
* SSH into [mpp8gzx]@portal.cs.virgina.edu
* cd to wherever you would like to place the project
* Run: git clone git@github.com:UVA-CAMA/FAIRStream.git

### **Set up Anaconda:**
* Run: module load anaconda3
* Upload tfbsi.yaml to your portal.cs.virgina.edu 
* (this YAML file can be found in the same GDrive folder as these instructions)
* Here is one way to transfer files over SSH 
* In the same folder as tfbsi.yaml, Run: conda env create -f tfbsi.yaml
* This might take a really long time, but hopefully less than 20 mins… if it takes much longer, then something is wrong. Contact me if you get stuck.
* Run: 
* python -m ipykernel install --user --name tfbsi --display-name "Python 3.7.10 (tfbsi)"

### **(Alternative) Set up venv:**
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

### **Upload CSV Pool:**
* Navigate to the same folder where you placed FAIRStream 
* Ex: If you have ~/bsi/FAIRStream/FAIRStream you should navigate to ~/bsi
* Upload CSV Pool to this folder
* For large files, rsync is probably faster, but scp will work like before
* Run: unzip csv_pool.zip
* This will also take a while

### **Usage**
* Setup for usage (do this every time you use FAIRStream):
* cd to the same folder that contains csv_pool/ and FAIRStream/
* Activate necessary modules: module load anaconda3 cudnn cuda-toolkit
* Run: conda activate tfbsi
* From this point, you can create a new project in the projects folder and begin using FAIRStream
* In order to import FAIRStream correctly, you may have to create your .py/.ipynb in the FAIRStream/FAIRStream/ folder, alongside with the existing tutorial projects

## **Steps to Run FAIRStream on Local Machine [Jupyter Notebook]**
### **Initial Setup**
* Download FAIRStream from Github (https://github.com/JiaxingQiu/FAIRStream). 
* Use the terminal to set up a virtual environment:
python3 -m pip install --user -U -virtualenv
cd $[file_path] (where you want the virtual environment to exist)
python3 -m virtualenv my_env
* On your local machine, put the downloaded FAIRStream folder into the environment you created. 
* Download the csv pool and put it into the environment you created. 
* Download the appropriate metadata (JSON files) and put them in the environment you created. 

### **Usage**
* Activate the virtual environment with:
cd $[file_path]
source my_env/bin/activate
* Open jupyter notebook with:
jupyter notebook
* From the jupyter notebook homepage, click into your virtual environment folder. 
* Click into the FAIRStream subfolder and then into the second FAIRStream subfolder. 
* Create a new jupyter notebook. Import FAIRStream and any other required modules. 
* In the Jupyter notebook, specify the csv path: csv_pool_path = '/Users/louisa/ML_PATH/my_env/csv_pool'
* In the Jupyter notebook, set the working directory to the location of the metadata: work_dir = '/Users/louisa/ML_PATH/my_env/FAIRStream/FAIRStream/case_txp'


