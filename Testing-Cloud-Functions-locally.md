## External Docu
 - [Cloud Functions Local Development](https://cloud.google.com/functions/docs/running/overview)
 - [Run functions with Functions Framework](https://cloud.google.com/functions/docs/running/function-frameworks#functions-local-ff-configure-python)


## Commands

The following table contains the commands needed for executing the corresponding cloud function.

|Function Name | Command |
| ------------ | ------- |
| `health`     | `functions-framework --target "get_health" --source "src/health/main.py" --signature-type "http" --port 8888` |