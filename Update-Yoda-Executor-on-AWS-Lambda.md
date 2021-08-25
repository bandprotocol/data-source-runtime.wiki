When there is new release of Yoda Executor, it is possible to modify existing AWS Lambda and update its source code. Here is the steps to update it.

## Step 1: Confirm the configuration

- Python 3.8 in "Runtime settings"
![](https://i.imgur.com/gRfn9dd.png)

- 1024 MB Memory and 12 sec Timeout in "Basic settings"
![](https://i.imgur.com/9ja0vBS.png)

- MAX_DATA_SIZE 512 and MAX_EXECUTABLE 8192 in "Environment variables"
![](https://i.imgur.com/BUeBwGO.png)

## Step 2: Upload new Source Code

This can be done by uploading new zip file to Lambda, which [can be found here](https://github.com/bandprotocol/data-source-runtime/releases/download/v2.0.1/lambda-yoda.zip)

![](https://i.imgur.com/1MIIxYj.png)

![](https://i.imgur.com/H4NBvHg.png)

After clicking **Save**, it's all done. That was easy!