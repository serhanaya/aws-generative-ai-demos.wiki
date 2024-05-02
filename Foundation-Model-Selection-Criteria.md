Using Amazon Bedrock:

**Evaluation Approaches**

The AWS Bedrock Model Evaluation service offers three ways to evaluate foundation models:

* **Automatic:**
    * Specify the task type (e.g., text summarization).
    * Select a built-in dataset (Gigawatt, XM) or provide your own data.
    * Choose from limited metrics (accuracy, toxicity, robustness).
* **Humans (Bring your own work team):**
    * You provide the team to do the evaluation.
    * Supports more metrics types than the automatic approach. 
    * Select metrics, data sets, and rating methods (Likert scale, thumbs up/down).
* **Humans (AWS Managed Work Team):**
    * Hire an AWS team to do the evaluation.   
    * Similar to bringing your own team, but AWS handles the staffing.

**Steps for Hands-On Implementation**

The tutorial outlines how to implement each approach using the AWS console. Key steps include:

1. **Give the evaluation a name and description.**
2. **Select the foundation model(s) to evaluate.** 
3. **Define the task type.**
4. **Choose appropriate metrics.**
5. **Provide a data set** (built-in or your own via an S3 bucket).
6. **Specify an S3 bucket to store the results.**
7. **For human-based evaluations, set up IAM roles and define instructions for the evaluation team.**
