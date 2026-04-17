# Discover APIs on AWS API Gateway

WSO2 API Manager can discover existing REST APIs from AWS API Gateway and bring them under the WSO2 control plane. After discovery, you can publish those APIs in the Developer Portal and let application developers discover and invoke them through WSO2 API Manager.

This guide follows the simplest discovery path:

1. Prepare AWS access for discovery.
2. Register AWS as a federated gateway in WSO2 API Manager.
3. Set **Plan Mapping** to **No mapping** during gateway onboarding.
4. Wait for the API to be discovered.
5. Publish the discovered API.
6. Consume the API by using the security model already configured in AWS.

!!!note
    WSO2 API Manager manages discovery, subscriptions, and DevPortal access. AWS API Gateway still owns runtime validation, usage plans, stage attachment, and any custom authorizer logic.

## Before You Begin

Make sure you have the following before you start:

- An existing AWS REST API that is already deployed to an AWS API Gateway stage.
- Access to a running WSO2 API Manager instance.
- Permission to sign in to the WSO2 Admin Portal, Publisher Portal, and Developer Portal.

## Step 1: Create AWS Credentials for Gateway Registration

1. Sign in to the [AWS Console](https://console.aws.amazon.com/).
2. Search for **IAM** and open the service.
3. Go to **Users** under **Access Management**.
4. Create an IAM user with permission to manage AWS API Gateway resources.
5. Generate an **Access key** and **Secret access key** for that user.
6. Select **Third-party service** as the access-key use case.

For a quick start, you can use the managed policy `AmazonAPIGatewayAdministrator`.

!!!note
    Do not use the AWS account root credentials. Use a dedicated IAM user instead. For more information, see [Best practices for managing AWS access keys](https://docs.aws.amazon.com/general/latest/gr/aws-access-keys-best-practices.html).

Result: You have the AWS credentials required to register AWS API Gateway in WSO2 API Manager.

## Step 2: Register AWS API Gateway in WSO2 API Manager

1. Start WSO2 API Manager.
2. Sign in to the Admin Portal.

   `https://<hostname>:9443/admin`

   `https://localhost:9443/admin`

3. Add a new gateway environment.
4. Set **Gateway Type** to **AWS Gateway**.
5. Set **Gateway Mode** to **Read Only** if you only want discovery, or **Read Write** if you also want WSO2 API Manager to deploy APIs to AWS later.
6. Under **Gateway Connector Configurations**, enter the AWS connection details required by your environment, including the access key and secret key from Step 1.
7. Set **API Discovery Scheduling Interval** to a small value such as `1` minute while you complete this quick start.

At this point, the Admin Portal also shows a **Plan Mapping** section during onboarding.

- **Local Tier** means a local WSO2 subscription plan. WSO2 API Manager includes default plans such as `Bronze`, `Silver`, `Gold`, and `Unlimited`.
- **Remote Plan** means an AWS usage plan.
- **No mapping** means WSO2 API Manager will not generate an AWS API key for subscriptions created with that local WSO2 tier.

For this discovery guide, use the safe default:

1. In **Plan Mapping**, change every local WSO2 tier to **No mapping**.
2. Save the gateway environment.

!!!warning
    Set every row to **No mapping** before saving. The onboarding UI loads remote plans automatically, and you should not assume the initial selection is correct.

If you want WSO2 API Manager to generate AWS API keys for discovered APIs, complete this discovery guide first and then follow [Consume Discovered AWS APIs with API Keys]({{base_path}}/api-gateway/federated-gateways/aws/consume-discovered-aws-apis-with-api-keys/).

   [![add aws gateway discovery environment]({{base_path}}/assets/img/deploy/add-aws-gw-environment.png){: style="width:90%"}]({{base_path}}/assets/img/deploy/add-aws-gw-discovery.png)

   Replace this with a screenshot of the Admin Portal form that shows the AWS gateway environment details together with the **Plan Mapping** section.

Result: AWS is registered as a federated gateway environment in WSO2 API Manager for discovery, with all plan mappings intentionally set to **No mapping**.

## Step 3: Wait for the API to Be Discovered

1. Sign in to the Publisher Portal.

   `https://<hostname>:9443/publisher`

   `https://localhost:9443/publisher`

2. Go to the **APIs** page.
3. Wait for the configured discovery interval to pass.
4. Refresh the page and verify that the AWS API appears in the list of APIs.

Result: The API is now visible in the Publisher Portal as a discovered federated API.

!!!note
    The current discovery flow is schedule-driven. If you set the interval to `1`, discovery should happen within about a minute.

!!!tip
    If the API does not appear after one discovery cycle, wait for one more cycle and then recheck the AWS region and AWS credentials configured in the gateway environment.

## Step 4: Publish the Discovered API to the Developer Portal

1. In the Publisher Portal, open the discovered API.
2. From the left menu, go to **Lifecycle**.
3. Click **Publish**.

Result: The discovered AWS API is now available in the Developer Portal.

## Step 5: Consume the API

1. Sign in to the Developer Portal.

   `https://<hostname>:9443/devportal`

   `https://localhost:9443/devportal`

2. Open the discovered API.
3. Consume the API by using the security model that is already configured in AWS, such as OAuth2, JWT, or another existing runtime security mechanism.

If you want WSO2 API Manager to generate AWS API keys for discovered APIs, see [Consume Discovered AWS APIs with API Keys]({{base_path}}/api-gateway/federated-gateways/aws/consume-discovered-aws-apis-with-api-keys/).

Result: The API is discovered, published, and ready to be consumed by using the existing AWS-side security model or the separate WSO2-managed API-key flow.
