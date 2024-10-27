# Provision an Azure Machine Learning workspace

To create the Azure Machine Learning workspace and compute resources, you’ll use the Azure CLI. All necessary commands are grouped in a Shell script for you to execute.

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
 ./setup.sh
```