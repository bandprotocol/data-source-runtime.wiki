When there is new release of Yoda Executor, it is possible to modify existing Google Cloud Function and update its source code. Here is the steps to update it.

## Step 1: Edit the Function

This can be done by clicking **Edit** on Cloud Function. 

![](https://i.imgur.com/5u2Vp6x.png)

***

Make sure that `MAX_DATA_SIZE` is set to 512. Then, click **Next** to go to "code" step.

![](https://i.imgur.com/0n5fGL6.png)

***

Next, click **Source code** drop down, confirm Python 3.8, and click **ZIP Upload**. The new version of ZIP file [can be found here](https://github.com/bandprotocol/data-source-runtime/releases/download/v2.0.1/google-cloud-function.zip).

![](https://i.imgur.com/O8tFA4i.png)

***

Then, upload the new zip file, and choose your existing stage bucket to store them.

![](https://i.imgur.com/obkIHos.png)

***

Finally, click **Deploy**, and that's it. That was easy!