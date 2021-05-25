When there is new release of Yoda Executor, it is possible to modify existing Google Cloud Function and update its source code. Here is the steps to update it.

## Step 1: Edit the Function

This can be done by clicking **Edit** on Cloud Function. Then, click **Next** to go to "code" step.

![](https://i.imgur.com/5u2Vp6x.png)

***

Next, click **Source code** drop down and click **ZIP Upload**. The new version of ZIP file [can be found here](https://github.com/bandprotocol/data-source-runtime/releases/download/v2.0.0/google-cloud-function.zip).

![](https://i.imgur.com/mPRpnjx.png)

***

Then, upload the new zip file, and choose your existing stage bucket to store them.

![](https://i.imgur.com/obkIHos.png)

***

Finally, click **Deploy**, and that's it. That was easy!