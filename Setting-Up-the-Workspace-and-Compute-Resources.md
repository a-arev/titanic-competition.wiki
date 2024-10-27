# Recreating the Azure Machine Learning workspace

To recreate the Azure Machine Learning workspace and compute resources, you’ll use the Azure CLI. All necessary commands are found in a Shell script for you to execute.

1. Open Azure Portal at `https://portal.azure.com/` 
2. Select the [>_] (Cloud Shell) button at the top of the page to the right of the search box. This opens a Cloud Shell pane at the bottom of the portal.
3. Select Bash if asked. The first time you open the cloud shell, you will be asked to choose the type of shell you want to use (Bash or PowerShell).
4. Check that the correct subscription is specified and that No storage account required is selected. Select Apply.
5. Enter the following commands in the terminal to clone this repo: 
```
rm -r titanic-competition -f
git clone https://github.com/a-arev/titanic-competition titanic-competition
``` 
> Use `SHIFT + INSERT` to paste your copied code into the Cloud Shell.

5. Enter the following commands after the repo has been cloned, to change to the folder for this lab and run the setup.sh script it contains:
```
cd titanic-competition
chmod +x setup.sh
 ./setup.sh
```

# Clone the Competition Materials

To use the setup files in this repo (scripts, YAML files) using the Python SDK, you’ll need to clone the lab materials into the workspace.

1. In the Azure portal, navigate to the Azure Machine Learning workspace named mlw-titanic-11235.
2. Select the Azure Machine Learning workspace, and in its Overview page, select Launch studio. Another tab will open in your browser to open the Azure Machine Learning studio.
3. Close any pop-ups that appear in the studio.
4. Within the Azure Machine Learning studio, navigate to the Compute page and verify that the compute instance and cluster you created in the previous section exist. The compute instance should be running, the cluster should be idle and have 0 nodes running.
5. In the Compute instances tab, find your compute instance, and select the Terminal application.
6. In the terminal, install the Python SDK on the compute instance by running the following commands in the terminal:
```
pip uninstall azure-ai-ml
pip install azure-ai-ml
```
7. Run the following command to clone a Git repository containing notebooks, data, and other files to your workspace:
```
git clone https://github.com/a-arev/titanic-competition titanic-competition
```
> Ignore any (error) messages that say that the packages were not installed.
8. When the command has completed, in the Files pane, click ↻ to refresh the view and verify that a new Users/your-user-name/titanic-competition folder has been created.