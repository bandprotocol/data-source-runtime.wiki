Google Cloud Platform provides function executor service called "Google Cloud Function". Yoda's executor runtime can be deployed on Google Cloud Function by following this instructions.

In your Google cloud platform account, go to [Cloud Functions Page](https://console.cloud.google.com/functions) and click **Create function**.

<img src="https://i.imgur.com/BaYqouG.png" width=800 />

## Step 1: Setup HTTP Triggers

Follow the following steps:
* Choose your **Function name** and **Region**
* Set **Trigger type** to HTTP
* For **Authenication**, choose Allow unauthenicated invocations

<img src="https://i.imgur.com/FOlt2gw.png" width=600 />

## Step 2: Configure Runtime and Environment Variables

Scroll further to **VARIABLES, NETWORKING, AND ADVANCED SETTINGS** in **ADVANCED** section. We recommend using 1 GiB RAM and 12 seconds timeout.

<img src="https://i.imgur.com/CT3HR1z.png" width=600 />

Then, create new environment variables for the runtime below.

| Key | Value |
| :-- | :-- |
| `MAX_EXECUTABLE` | 8192 |
| `MAX_DATA_SIZE` | 256 |

<img src="https://i.imgur.com/hILIEcJ.png" width=600 />

Click **next** to go to the code setting.

## Step 3: Upload Runtime Source Code

1. Choose **Runtime** to `Python 3.7.`
2. Set **Entry point** to `execute`
3. Choose **Source code** to `ZIP Upload`
4. You need to upload [the runtime zip](https://github.com/bandprotocol/data-source-runtime/releases/download/v2.0.0/google-cloud-function.zip).
5. For **Stage bucket**, if you don't have an existing stage bucket, create a new one.

<img src="https://i.imgur.com/4Xc0COh.png" width=800 />

## Step 4: Deploy the Function

Click **Deploy** at the bottom of the current page. If the deployment is successful, You will see the correct symbol.

<img src="https://i.imgur.com/iGdsIio.png" width=800 />

## Step 5: Test the function

Let's get `Trigger URL` by clicking the function name and go to `Trigger` tab. 

<img src="https://i.imgur.com/d0hIYtu.png" width=800 />

You can test the endpoint using `curl` with following command

```
curl --location --request POST '<your_trigger_url>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "executable": "IyEvdXNyL2Jpbi9lbnYgcHl0aG9uMwoKaW1wb3J0IHN5cwoKZGVmIG1haW4oZGF0YSk6CiAgICByZXR1cm4gZGF0YQoKCmlmIF9fbmFtZV9fID09ICJfX21haW5fXyI6CiAgICB0cnk6CiAgICAgICAgcHJpbnQobWFpbigqc3lzLmFyZ3ZbMTpdKSkKICAgIGV4Y2VwdCBFeGNlcHRpb24gYXMgZToKICAgICAgICBwcmludChzdHIoZSksIGZpbGU9c3lzLnN0ZGVycikKICAgICAgICBzeXMuZXhpdCgxKQo=",
    "calldata": "\"Hello lambda\"",
    "timeout": 3000
}'
```

The expected result should be:

```
{
    "returncode": 0,
    "stdout": "Hello lambda\n",
    "stderr": "",
    "error": "",
    "version": "google-cloud-function:1.1.2"
}
```