When there is a new release of Yoda Executor, it is possible to modify the existing AWS Lambda and update its source code. Here are the steps to update it.

## Step 1: Confirm the configuration

- Python 3.13 in "Runtime settings"
    <dl>
        <img src="https://user-images.githubusercontent.com/26691764/175244079-fc08ebfb-6ba4-4f55-8dab-d459b2f0e992.png" width="800"/>
    </dl>
- 1024 MB Memory and 12 sec Timeout in "Basic settings"
    <dl>
        <img src="https://i.imgur.com/qyTX3ju.png" width="800"/>
    </dl>
- Environment variables -> MAX_DATA_SIZE=512, MAX_EXECUTABLE=8192
    <dl>
        <img src="https://i.imgur.com/BUeBwGO.png" width="800"/>
    </dl>

## Step 2: Upload new Source Code!


This can be done by uploading new zip file to Lambda, which [can be found here](https://github.com/bandprotocol/data-source-runtime/releases/download/v2.0.5/lambda-executor.zip)

![](https://i.imgur.com/1MIIxYj.png)

<img width="833" alt="image" src="https://user-images.githubusercontent.com/26691764/175246603-45fb46c5-6588-484a-be76-b5c1347e4294.png">


## Step 3: Test you endpoint
```shell
curl --location --request POST '<your_api_endpoint>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "executable": "IyEvdXNyL2Jpbi9lbnYgcHl0aG9uMwoKaW1wb3J0IHN5cwoKZGVmIG1haW4oZGF0YSk6CiAgICByZXR1cm4gZGF0YQoKCmlmIF9fbmFtZV9fID09ICJfX21haW5fXyI6CiAgICB0cnk6CiAgICAgICAgcHJpbnQobWFpbigqc3lzLmFyZ3ZbMTpdKSkKICAgIGV4Y2VwdCBFeGNlcHRpb24gYXMgZToKICAgICAgICBwcmludChzdHIoZSksIGZpbGU9c3lzLnN0ZGVycikKICAgICAgICBzeXMuZXhpdCgxKQo=",
    "calldata": "\"Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industrys standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages.\"",
    "timeout": 3000
}'
```
The expected result should be:
```json
{
    "returncode": 0,
    "stdout": "Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industrys standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages.\n",
    "stderr": "",
    "error": "",
    "version": "lambda:2.0.5"
}
```

After clicking **Save**, it's all done. That was easy!