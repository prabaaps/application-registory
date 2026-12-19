# application-registory

This repository starts an AWS CodeBuild build when a pull request is merged into
`main`. CodeBuild builds the merged commit from this repository, using a
buildspec fetched from another repository.

## Prerequisites

- The workflow is committed to the `main` branch, and GitHub Actions is
  enabled for this repository.
- You can create IAM roles and policies and a CodeBuild project in the target
  AWS account.
- The target AWS region is known.
- The buildspec repository and the selected ref contain the required buildspec.
  The workflow runner needs read access to that repository.
- The CodeBuild project can access any resources required by the build (for
  example, artifact buckets, logs, and deployment targets).

## Configure AWS

1. In the target AWS account and region, create a CodeBuild project with this
   repository as its source. Connect the repository using the supported GitHub
   or GitHub App/CodeConnections integration. Configure its environment,
   artifacts, logs, and CodeBuild service role for the build. The CodeBuild
   service role needs the permissions required by the buildspec.
2. Do not configure a CodeBuild webhook for this trigger; GitHub Actions starts
   the build. The workflow passes the merged commit SHA as the source version
   and passes the buildspec contents as an override.
3. Configure GitHub as an IAM OIDC identity provider if the account does not
   already have one:
   `https://token.actions.githubusercontent.com`, with audience
   `sts.amazonaws.com`.
4. Create an IAM role for the workflow. Use a trust policy restricted to this
   repository and the `pull_request` subject. Replace `<ACCOUNT_ID>`,
   `<OWNER>`, and `<REPO>` with your values:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": {
           "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
         },
         "Action": "sts:AssumeRoleWithWebIdentity",
         "Condition": {
           "StringEquals": {
             "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
             "token.actions.githubusercontent.com:sub": "repo:<OWNER>/<REPO>:pull_request"
           }
         }
       }
     ]
   }
   ```

5. Attach a permissions policy to that role that allows starting only the
   intended CodeBuild project. Replace the placeholders:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": "codebuild:StartBuild",
         "Resource": "arn:aws:codebuild:<AWS_REGION>:<ACCOUNT_ID>:project/<CODEBUILD_PROJECT_NAME>"
       }
     ]
   }
   ```

## Configure GitHub

In the current repository, open **Settings → Secrets and variables → Actions**
and add the following repository variables:

| Variable | Value |
| --- | --- |
| `AWS_REGION` | AWS region containing the CodeBuild project, e.g. `us-east-1`. |
| `CODEBUILD_PROJECT_NAME` | Existing CodeBuild project name. |
| `BUILDSPEC_REPOSITORY` | Buildspec repository in `owner/repository` format. |
| `BUILDSPEC_REF` | Branch, tag, or commit SHA containing the buildspec. |
| `BUILDSPEC_PATH` | Buildspec path relative to that repository's root, e.g. `buildspec.yml`. |

Add these repository secrets:

- `AWS_ROLE_ARN`: ARN of the IAM role created above.
- `BUILDSPEC_REPO_TOKEN`: optional token with read access to the buildspec
  repository. Set it if the default `GITHUB_TOKEN` cannot read that repository
  (for example, when it is private and in another repository).

## Deploy and verify

1. Commit and push `.github/workflows/codebuild-on-merge.yml` and this README to
   `main`.
2. Confirm the repository variables and secrets above are set, and that the
   CodeBuild project uses this repository as its source.
3. Merge a test pull request into `main`.
4. In **Actions**, confirm the “Start CodeBuild after PR merge” workflow
   completes. In the AWS CodeBuild console, confirm a build starts for the
   merged commit and uses the selected buildspec.

Pin `BUILDSPEC_REF` to a commit SHA when you need reproducible buildspec
versions.
