# Consume Discovered AWS APIs with API Keys

Use this guide if you have already discovered an existing AWS API in WSO2 API Manager and now want application developers to generate AWS API keys through the WSO2 Developer Portal.

Complete [Discover APIs on AWS API Gateway]({{base_path}}/api-gateway/federated-gateways/aws/discover-apis-on-aws-api-gateway/) first. During that guide, you most likely saved the AWS gateway environment with all **Plan Mapping** rows set to **No mapping**. In this guide, you will replace those `No mapping` values with the correct AWS usage plans.

For the full WSO2 API-key generation and usage flow in the Developer Portal, including key restrictions and generic invocation patterns, see [Secure APIs with API Keys]({{base_path}}/api-security/runtime/api-authentication/secure-apis-using-api-keys/). This page only covers the AWS-specific steps needed for discovered federated APIs.

## Before You Begin

Make sure the following are already complete:

- The AWS API is already discovered in WSO2 API Manager.
- The discovered API is published to the Developer Portal.
- The AWS API uses `HEADER` as the API key source.
- The methods that should require API keys have **API Key Required** enabled.
- The AWS API is already deployed to the stage that application developers will invoke.

## Step 1: Review the Local WSO2 Subscription Plans

Before you create AWS usage plans, review the local WSO2 subscription plans that you want to expose to application developers.

- WSO2 API Manager includes default local subscription plans such as `Bronze`, `Silver`, `Gold`, and `Unlimited`.
- You might also have custom subscription plans.
- In the gateway onboarding UI, these plans appear in the **Local Tier** column of **Plan Mapping**.

If you need to review or manage them first, see [Managing Subscription Policies]({{base_path}}/administer/rate-limiting/manage-subscription-policies/).

Result: You know which local WSO2 subscription plans should issue AWS API keys.

## Step 2: Create Matching AWS Usage Plans

1. Sign in to the AWS Console.
2. Open **API Gateway**.
3. Go to **Usage Plans**.
4. Create AWS usage plans that match the local WSO2 subscription plans you want to support.
5. Configure the intended throttling and quota settings in each AWS usage plan.
6. Attach the deployed AWS API stage to the usage plans that should grant runtime access.

Use the following mapping approach:

| WSO2 local plan | What to compare in WSO2 | AWS object to create or map | When to use `No mapping` |
| --- | --- | --- | --- |
| `Bronze`, `Silver`, `Gold`, or custom tier | Plan name, quota intent, and throttling intent | AWS Usage Plan | When that WSO2 tier should not create an AWS API key |

!!!tip
    Try to mirror the local WSO2 subscription plans in AWS instead of creating unrelated AWS usage plans. This makes the **Plan Mapping** table easier to understand and avoids confusing developers later.

Result: AWS usage plans exist for the local WSO2 plans that should issue API keys.

## Step 3: Enable API Key Requirement in AWS

1. In AWS API Gateway, open the same API that you discovered in WSO2 API Manager.
2. Match it by the API name and deployed stage that you already confirmed in the Publisher Portal.
3. For each method that should require API key access, enable **API Key Required**.
4. Save the changes.
5. Redeploy the API if needed so the stage uses the updated method configuration.

!!!note
    WSO2 API Manager can generate the AWS API key, but runtime access still depends on the AWS stage and usage-plan configuration being correct.

Result: The AWS API is ready to enforce API-key-based access at runtime.

## Step 4: Replace `No mapping` with AWS Usage Plans

1. Sign in to the WSO2 Admin Portal.

   `https://<hostname>:9443/admin`

   `https://localhost:9443/admin`

2. Edit the AWS gateway environment you created during discovery.
3. In **Plan Mapping**, wait until the remote AWS usage plans are loaded.
4. Review the mapping table:
   - **Local Tier** is the local WSO2 subscription plan.
   - **Remote Plan** is the AWS usage plan.
   - **No mapping** means that tier will not generate an AWS API key.
5. Replace `No mapping` with the correct AWS usage plan for each local tier that should issue API keys.
6. Leave a local tier as **No mapping** if that tier should not issue AWS API keys.
7. Save the gateway environment.

!!!warning
    Review every row before saving. The onboarding UI can auto-load remote plans, so do not assume the initial selection already matches the intended AWS usage plan.

Result: WSO2 API Manager now knows which AWS usage plan to use when it provisions an AWS API key for a subscription.

## Step 5: Generate the API Key in the Developer Portal

1. Sign in to the Developer Portal.

   `https://<hostname>:9443/devportal`

   `https://localhost:9443/devportal`

2. Open the discovered API.
3. Go to **Credentials**.
4. Create an application if you do not already have one.
5. Subscribe the application to the API by using a mapped WSO2 subscription plan.
6. In the subscription row, use **PROD KEYS** or **SANDBOX KEYS** depending on the key type you need.
7. Generate the credentials and copy the generated API key.

For the full Developer Portal API-key flow, including restrictions and additional options, see [Secure APIs with API Keys]({{base_path}}/api-security/runtime/api-authentication/secure-apis-using-api-keys/).

Result: You now have an AWS API key generated through WSO2 API Manager.

## Step 6: Invoke the API with `x-api-key`

Invoke the discovered API by using the generated AWS API key in the AWS header expected by the runtime.

```bash
curl -H "x-api-key: <YOUR_API_KEY>" \
  "https://<api-id>.execute-api.<region>.amazonaws.com/<stage>/<resource>"
```

For more details about API-key usage patterns in WSO2 API Manager, see [Secure APIs with API Keys]({{base_path}}/api-security/runtime/api-authentication/secure-apis-using-api-keys/).

Result: The request reaches the AWS runtime by using the API key generated through WSO2 API Manager.

## Optional: Tighten Runtime Access in AWS

By default, AWS API keys are usage-plan scoped. That means one generated API key can access every API and stage attached to the mapped AWS usage plan. This is the simplest starting point for federated API-key support.

If you need stricter runtime behavior, implement it in AWS as an additional pattern:

- Use an API-scoped Lambda authorizer if the same AWS usage plan should not automatically grant access to every API attached to that plan.
- Add custom runtime logic if you need stricter subscription-required behavior than the native AWS usage-plan model provides.

For a reference implementation, see [README.md](/home/dasunw/development/repos/wso2-apim-gw-connectors/aws/components/aws.gw.manager/src/main/resources/lambda/api-scoped-apikey-authorizer/README.md).

!!!note
    These advanced runtime controls are optional and customer-owned. WSO2 API Manager does not automatically create or configure AWS Lambda authorizers during discovery.
