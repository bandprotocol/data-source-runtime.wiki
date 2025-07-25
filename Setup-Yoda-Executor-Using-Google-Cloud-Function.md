Google Cloud Platform provides a serverless code execution service called **Google Cloud Function (GCF)**. Yoda's executor runtime can be deployed on GCF to enable code execution in a sandboxed environment.

> ⚠️ **Security Notice:**  
> For security reasons, **DO NOT deploy the executor function in your main GCP project.**  
> Instead:
> - **Create a separate, isolated GCP project** solely for the executor. This ensures it cannot impact your production or sensitive services.  
> - **Use a custom service account with no permissions** to run the Cloud Function. Do not use the default service account, which often has excessive permissions.

---

## Step 1: Create a New Isolated GCP Project

Before deploying the executor, set up a new GCP project to isolate the runtime from your main infrastructure.

1. Go to the [GCP Console](https://console.cloud.google.com/) and click **Create Project**.
2. Name it clearly, e.g., `yoda-executor`.
3. After creation, **switch into this new project**.


## Step 2: Create a No-Permission Service Account

1. Navigate to [IAM & Admin > Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts).
2. Click **Create Service Account**.
3. Name it (e.g., `yoda-executor`) and leave all roles empty. **Do not assign any permissions**.
4. Once created, go to the service account’s settings and:
    - **Disable key creation** if not needed.
    - **Restrict user access** to only essential members.

## Step 3: Create the Cloud Function

In the isolated project:

1. Go to the [Cloud Functions page](https://console.cloud.google.com/functions).
2. Click **Create Function**.

<img src="https://i.imgur.com/BaYqouG.png" width="800" />

### Configure Basic Settings:

- **Function name**: e.g., `yoda-executor`
- **Region**: Choose your preferred region
- **Trigger type**: HTTPS
- **Authentication**: Allow unauthenticated invocations

<img src="https://github.com/user-attachments/assets/e85f8849-33f1-46f8-b163-9dccc23c6fb2" width="542" />

## Step 4: Configure Runtime and Environment Variables

Under **Runtime, build, connections and security settings**:

- **Runtime Memory**: 1 GiB
- **Timeout**: 12 seconds
- **Service Account**: Use the custom service account created in Step 2 (not the default one)

Set these environment variables:

| Key             | Value |
|----------------|-------|
| `MAX_EXECUTABLE` | 512   |
| `MAX_DATA_SIZE`  | 4096  |

<img src="https://github.com/user-attachments/assets/b976e319-8d1a-42dc-aa28-2f9964cb79f3" width="600" />

Click **Next** to proceed.

## Step 5: Upload Runtime Source Code

1. Set **Runtime** to `Python 3.9`
2. Set **Entry point** to `execute`
3. Set **Source code** to `ZIP Upload`
4. Upload the [runtime zip](https://github.com/bandprotocol/data-source-runtime/releases/download/v2.0.4/gcf-executor.zip)
5. For **Stage bucket**, create one if needed

<img src="https://i.imgur.com/bI6iNZE.png" width="800" />

## Step 6: Deploy the Function

Click **Deploy**. Upon successful deployment, a green check will appear.

<img src="https://i.imgur.com/css7PVk.png" width="800" />

## Step 7: Test the Function

Get the **Trigger URL** from the function's **Trigger** tab.

<img src="https://i.imgur.com/d0hIYtu.png" width="800" />

You can test the endpoint using `curl` with the following command

```
curl --location --request POST '<your_trigger_url>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "executable": "IyEvdXNyL2Jpbi9lbnYgcHl0aG9uMwoKaW1wb3J0IHN5cwoKZGVmIG1haW4oZGF0YSk6CiAgICByZXR1cm4gZGF0YQoKCmlmIF9fbmFtZV9fID09ICJfX21haW5fXyI6CiAgICB0cnk6CiAgICAgICAgcHJpbnQobWFpbigqc3lzLmFyZ3ZbMTpdKSkKICAgIGV4Y2VwdCBFeGNlcHRpb24gYXMgZToKICAgICAgICBwcmludChzdHIoZSksIGZpbGU9c3lzLnN0ZGVycikKICAgICAgICBzeXMuZXhpdCgxKQo=",
    "calldata": "\"Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industrys standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages.\"",
    "timeout": 3000
}'
```

The expected result should be:

```
{
    "err": "",
    "returncode": 0,
    "stderr": "",
    "stdout": "Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industrys standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages.\n",
    "version": "google-cloud-function:2.0.4"
}
```