When there is new release of Yoda Executor, it is possible to modify existing AWS Lambda and update its source code. Here is the steps to update it.

## Step 1: Confirm the configuration

- Python 3.8 in "Runtime settings"

![](https://i.imgur.com/gRfn9dd.png)

- 1024 MB Memory and 12 sec Timeout in "Basic settings"

![](https://i.imgur.com/9ja0vBS.png)

- MAX_DATA_SIZE **512** and MAX_EXECUTABLE 8192 in "Environment variables"

![](https://i.imgur.com/BUeBwGO.png)

## Step 2: Upload new Source Code

This can be done by uploading new zip file to Lambda, which [can be found here](https://github.com/bandprotocol/data-source-runtime/releases/download/v2.0.1/lambda-yoda.zip)

![](https://i.imgur.com/1MIIxYj.png)

![](https://i.imgur.com/H4NBvHg.png)

## Step 3: Test you endpoint
```shell
curl --location --request POST '<your_api_endpoint>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "executable": "IyEvdXNyL2Jpbi9lbnYgcHl0aG9uMwoKaW1wb3J0IHN5cwoKZGVmIG1haW4oZGF0YSk6CiAgICByZXR1cm4gZGF0YQoKCmlmIF9fbmFtZV9fID09ICJfX21haW5fXyI6CiAgICB0cnk6CiAgICAgICAgcHJpbnQobWFpbigqc3lzLmFyZ3ZbMTpdKSkKICAgIGV4Y2VwdCBFeGNlcHRpb24gYXMgZToKICAgICAgICBwcmludChzdHIoZSksIGZpbGU9c3lzLnN0ZGVycikKICAgICAgICBzeXMuZXhpdCgxKQo=",
    "calldata": "\"Hello lambda\"",
    "timeout": 3000
}'
```
The expected result should be:
```json
{
    "returncode": 0,
    "stdout": "Hello lambda\n",
    "stderr": "",
    "error": "",
    "version": "lambda:2.0.1"
}
```

After clicking **Save**, it's all done. That was easy!