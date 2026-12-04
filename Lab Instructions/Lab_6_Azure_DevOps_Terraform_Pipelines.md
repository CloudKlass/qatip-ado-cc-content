# Lab 6: Terraform deployment to AWS using on-premises Azure DevOps Server

**QATIP AWS • Optional lab • AWS region `us-west-2` (Oregon)**

## Lab objectives

- Configure a Build Agent on the Azure DevOps Server.
- Create a DevOps project to deploy a Terraform module to AWS
- Install the Microsoft DevLabs Terraform extension into the ADO Server.
- Configure an AWS service connection.
- Configure an S3 bucket to store the Terraform state.
- Import the provided `main.tf` file as an existing Terraform module.
- Import the supplied `tf-pipeline.yaml` file as an existing YAML pipeline.
- Use the pipeline to install Terraform, initialise the S3 backend, validate, plan and apply changes to AWS.
- Verify that Terraform state is stored remotely in S3.
- If time permits, configure Azure Repos pull-request build validation so PRs run Terraform validation and planning but do not apply changes.

## Task 1: Prepare the local ADO Server agent

### 1.1 Identify the agent pool

1. Sign in to the ADO Server by opening a browser and navigating to `http://localhost/DefaultCollection/` 
2. Open **Collection settings > Agent pools** (the exact menu wording can vary by ADO Server release). Collection settings should be the cog icon in the very bottom left.
3. Open the 'Default' pool and go to the Agents tab

### 1.2 Install a self-hosted agent

1. In the agent pool, choose **New agent** and click "Download".
2. Once the file has downloaded, open explorer and navigate to the Downloads folder.
3. Right-click the downloaded file and select "Extract All...", enter a path of  `C:\ado-agent` and click extract.
4. Open an elevated PowerShell terminal to perform the initial installation and onfiguration steps. 
5. Type `cd /ado-agent` and then `./config.cmd`
6. When prompted enter the following values
  * Enter Server URL > http://localhost/DefaultCollection
  * Enter authentication Type > \<press enter>
  * Enter Agent Pool > \<press enter>
  * Enter Agent Name > \<press enter>
  * Enter Work folder > \<press enter>
  * Enter Run Agent as a Service > Y
  * Enter enable SERVICE_SID_TYPE_UNRESTRICTED for agent service > Y
  * Enter User account to use for the service > \<press enter>
  * Enter whether to prevent service starting immediately after configuration is finished? > \<press enter>

8. Return to **Collection settings > Agent pools > Default Pool > Agents** and confirm that the agent is online.

## Task 2: Install the Terraform extension

The pipeline uses the **Terraform** extension published by Microsoft DevLabs:

[Terraform extension – Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-devlabs.custom-terraform-tasks)

The extension provides the `TerraformInstaller@1` task, the `TerraformTask@5` task and an AWS service-connection type. This lab uses those tasks directly. 

### 2.1 Install from the Marketplace

1. Open the collection's **Extensions** or **Browse Marketplace** page (menu names vary by server release).
2. Search for **Terraform** by **Microsoft DevLabs**.
3. Select the extension and choose **Install** for the correct project collection.
4. Wait for installation to complete.

## Task 3: Create the S3 state bucket

Terraform's S3 backend bucket must exist before the pipeline runs `terraform init`.

1. Open the AWS console and go to S3
2. Click "Create Bucket"
3. Enter a bucket name of `terraform-state-yourname-123456` - replace yourname with either your own name or some other unique identifier.
4. Keep **Block all public access** enabled and ACLs disabled.
5. Enable bucket versioning so earlier state versions can be recovered.
6. Keep the organisation-approved server-side encryption settings.
7. Record the exact bucket name and confirm that its region is `us-west-2`.
8. Click "Create Bucket"

## Task 4: Create the ADO Server project and repository

1. Sign in to the configured ADO Server web portal and open the lab collection.
2. Create a new project and give it a name, for example `Terraform Pipeline Lab`. 
3. Open **Repos > Files**. Initialise the repository with a README if required. Confirm the default branch is `main`
4. Add a new file to the Repo and call it main.tf
4. In VS Code open the supplied `main.tf`and copy the entire contents, then paste them into the main.tf you have created in the repo.
5. Replace `REPLACE_WITH_STATE_BUCKET` with the exact state bucket name from Task 3.
6. Replace `REPLACE_WITH_TEST_BUCKET` with a different globally unique lowercase name, such as `terraform-test-yourname-123456`.
7. Confirm the provider region and S3 backend region are both `us-west-2`. Confirm the backend key is `ado-lab/terraform.tfstate`.
8. Save `main.tf`.
9. Open the supplied root pipeline file `tf-pipeline.yaml` in vscode and check the values at the top

```yaml
pool:
  name: 'Default'

variables:
  TF_VERSION: '1.10.5'
  AWS_SERVICE_CONNECTION: 'aws-lab-connection'
  TF_STATE_BUCKET: 'REPLACE_WITH_STATE_BUCKET'
  TF_STATE_KEY: 'terraform-lab/terraform.tfstate'
```

10. Change 'REPLACE_WITH_STATE_BUCKET' with the name of the bucket you created in task 3
11. Copy the contents of this file to the clipboard, then in the ADO Repo add a new file called `tf-pipeline.yaml` and paste in the copied contents. commit the changes.

Do not upload private keys, AWS credentials, Terraform state files, saved plan files, or local `.terraform` directories. Keep the supplied `.gitignore` in place if one is provided.

**Checkpoint:** the ADO Server repository's `main` branch contains `README.md`, `main.tf` and `tf-pipeline.yaml`. Neither replacement marker remains in `main.tf`. If this is the first project created on the new server, confirm that the project is in the intended collection.

## Task 5: Configure AWS authentication in ADO Server

1. In ADO Server open **Project settings > Service connections**.

2. Choose **New service connection** and select the AWS service-connection type supplied by the installed Microsoft DevLabs Terraform extension. It will be labelled **"AWS for Terraform"**.

3. Configure the connection with the provided Access key ID and secret access key, and set the AWS region to \`us-west-2\`. Enter the credentials directly into the service-connection's secure fields; do not put them in YAML or a terminal.

4. Name the connection exactly \`aws-lab-connection\`.

5. Select "Grant Permission to all Pipeleines" and then Save the connection. 

6. Confirm that the connection appears in the project service-connection list.

**Important:** the service connection name must match `aws-lab-connection` in the YAML. If you choose a different name, update the YAML before importing/running the pipeline.

## Task 6: Import the YAML pipeline into ADO Server

1. In ADO Server open **Pipelines > Pipelines**.
2. Choose **New pipeline**.
3. Select **Azure Repos Git** (or the equivalent local Git repository option) as the source.
4. Select the lab project and repository.
5. Choose **Existing Azure Pipelines YAML file**.
6. Select branch `main` and path `/azure-pipelines.yml`.
7. Choose **Continue** and review the YAML.
8. Save the pipeline with a name such as `Terraform AWS Deployment`.
9. If prompted, authorise the pipeline to use `Default` and `aws-lab-connection`.

The YAML is stored in the repository and selected by the pipeline definition. The pipeline checks out the repository associated with the definition; it does not need a hard-coded repository URL.

**Checkpoint:** the pipeline is imported from `/azure-pipelines.yml`, references the correct local agent pool and has permission to use the AWS service connection.

## Task 7: Run and verify the deployment

1. Confirm the self-hosted agent is online and idle.
2. Open the `Terraform AWS Deployment` pipeline and choose **Run pipeline**. Select branch `main`.
3. Review the run. The tasks should:
   - Check out the ADO Server repository.
   - Install the selected Terraform version using `TerraformInstaller@1`.
   - Run `terraform version`.
   - Initialise the S3 backend using the AWS service connection.
   - Validate the Terraform configuration.
   - Create a saved Terraform plan.
   - Apply that saved plan using the same AWS service connection.
4. Inspect the plan before allowing the apply step to proceed. For this training pipeline, the apply step runs automatically on non-PR builds. Use only a disposable lab AWS account and test resources.
5. In the AWS console, have the instructor or authorised operator verify that the test bucket named in `main.tf` exists in `us-west-2`.
6. Verify that the state object `terraform-lab/terraform.tfstate` exists in the separate state bucket.
7. Confirm that the run succeeded and inspect the task logs. Do not expose secrets when sharing logs.

The Terraform task receives AWS authentication from the ADO service connection. The workstation does not authenticate to AWS and does not pass credentials to the agent.

**Checkpoint:** the pipeline succeeds, the test bucket exists and the state object is stored in the state bucket.

## Task 8: Change and rerun the pipeline

1. In VS Code open `main.tf`.
2. Change the test bucket name by adding a few lowercase letters or digits, keeping it globally unique. Leave the state bucket and state key unchanged.
3. Save the file and commit/push the change to the `main` branch, or edit the file in **Repos > Files** and commit it.
4. The YAML's `main` branch CI trigger should start another pipeline run automatically.
5. Review the plan and apply logs. A bucket name cannot be changed in place, so Terraform will replace the test bucket. Verify the old empty test bucket has gone and the new one exists.

Do not change the backend bucket or key to resolve a state error. Do not manually delete the remote state.

## Optional – if time permits: pull-request validation

This is an optional extension to the lab. It is not required to complete the deployment exercise.

Azure Repos Git pull-request validation is configured through a branch policy rather than a YAML `pr:` trigger. The supplied YAML is written so that the Terraform plan runs for a PR validation build, while the Terraform apply step is skipped when `Build.Reason` is `PullRequest`.

1. Create a feature branch from `main`.
2. Change the test bucket name in `main.tf` on the feature branch and commit the change.
3. In ADO Server open **Repos > Branches**, find `main`, open its branch-policy settings and add a **Build validation** policy.
4. Select `Terraform AWS Deployment` as the validation pipeline. Set the policy to run automatically when a PR is created or updated. Use the required policy settings for your team.
5. Open a pull request from the feature branch into `main`.
6. Confirm the validation run checks out the PR merge result, installs Terraform, initialises the backend, validates and generates a plan.
7. Confirm that the apply step is skipped for the PR run.
8. Complete the PR only after the validation policy succeeds and the change has been reviewed.

When the PR is merged to `main`, the normal CI trigger runs and the apply step executes. Keep PR validation and deployment permissions appropriately restricted. For production, consider separating plan and apply into distinct stages and requiring an explicit approval before apply.
