When there is new release of Yoda Executor, it is possible to modify existing Google Cloud Function and update its source code. Here is the steps to update it.

## Step 1: Edit the Function

This can be done by clicking **Edit** on Cloud Function. 

![](https://i.imgur.com/5u2Vp6x.png)

***

Make sure that `MAX_DATA_SIZE` is set to **512**. Then, click **Next** to go to "code" step.

![](https://i.imgur.com/0n5fGL6.png)

***

Next, click **Source code** drop down, confirm Python 3.8, and click **ZIP Upload**. The new version of ZIP file [can be found here](https://github.com/bandprotocol/data-source-runtime/releases/download/v2.0.1/google-cloud-function.zip).

![](https://i.imgur.com/O8tFA4i.png)

***

Then, upload the new zip file, and choose your existing stage bucket to store them.

![](https://i.imgur.com/5F7XnWr.png)

***

Finally, test your endpoint
```shell
curl --location --request POST '<your_trigger_url>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "executable": "IyEvdXNyL2Jpbi9lbnYgcHl0aG9uMwoKaW1wb3J0IHN5cwoKZGVmIG1haW4oZGF0YSk6CiAgICByZXR1cm4gZGF0YQoKCmlmIF9fbmFtZV9fID09ICJfX21haW5fXyI6CiAgICB0cnk6CiAgICAgICAgcHJpbnQobWFpbigqc3lzLmFyZ3ZbMTpdKSkKICAgIGV4Y2VwdCBFeGNlcHRpb24gYXMgZToKICAgICAgICBwcmludChzdHIoZSksIGZpbGU9c3lzLnN0ZGVycikKICAgICAgICBzeXMuZXhpdCgxKQo=",
    "calldata": "\"Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industrys standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages.\"",
    "timeout": 3000
}'
```
The expected result should be
```json
{
    "returncode": 0,
    "stdout": "Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industrys standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages.\n",
    "stderr": "",
    "error": "",
    "version": "google-cloud-function:2.0.1"
}
```

Finally, click **Deploy**, and that's it. That was easy!