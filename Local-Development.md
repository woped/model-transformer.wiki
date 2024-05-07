# Prerequisites

## Software

To develop locally you will need to install the following software
 - [miniconda](https://docs.anaconda.com/free/miniconda/miniconda-install/) 


## Python & Dependencies

**Python**
The transformer is written in `Python 3.12.0`.
 > Creating a conda environment with pip and python installed using:  
 > `conda create -n GCF-BPMN-PNML-transformer python=3.12.0 pip`

**Dependencies**
All dependencies needed for the project are listed in the `requirements.txt` file. For local development you can directly install the dependencies from the `requirements.txt` file into your created conda environment. Do not forget to activate your environment beforehand.
 > Installing Dependencies from `requirements.txt`:  
 > `pip install -r requirements.txt`


## IDE

For local development we suggest the following IDE:
 - [Microsoft Visual Studio Code](https://code.visualstudio.com/)

Then perform the following action in VS Code:
 - Set the correct code Interpreter
   > Hit `CTRL` + `shift` + `P` and type Pthon: select interpreter and choose the created conda environment`GCF-BPMN-PNML-transformer`

 - Install the suggested Extensions
   > `Ruff`, `GitHub Actions`

 - Configure the testing environment
   > Go to the Testing Tab within VS Code and hit `Configure Python Tests`, then select `pytest` and the the `/test` directory.


---

# Running Cloud Functions Locally

## External Docs
 - [Cloud Functions Local Development](https://cloud.google.com/functions/docs/running/overview)
 - [Run functions with Functions Framework](https://cloud.google.com/functions/docs/running/function-frameworks#functions-local-ff-configure-python)

## Commands

The following table contains the commands needed for executing the corresponding cloud function.

|Function Name | Command |
| ------------ | ------- |
| `health`     | `functions-framework --target "get_health" --source "src/health/main.py" --signature-type "http" --port 8888` |