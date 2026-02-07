# Amazon SES Plugin Configuration

## Plugin
- **Name:** etailors_amazon_ses
- **Source:** https://github.com/pm-pmaas/etailors_amazon_ses
- **Installed via:** Composer in Dockerfile

## Step 1: Activate Plugin
1. Go to **Settings → Plugins**
2. Click **Install/Upgrade Plugins** button
3. Amazon SES should appear in the list

## Step 2: Configure Email Transport
1. Go to **Settings → Email Settings**
2. Select **Amazon SES** as mailer
3. Enter DSN:

```
mautic+ses+api://ACCESS_KEY:SECRET_KEY@default?region=us-east-1&ratelimit=14
```

## DSN Parameters

| Parameter  | Description                             |
| ---------- | --------------------------------------- |
| ACCESS_KEY | AWS IAM Access Key ID                   |
| SECRET_KEY | AWS IAM Secret Access Key (URL-encoded) |
| region     | AWS region (e.g. us-east-1)             |
| ratelimit  | Override SES max send rate (emails/sec) |
# AWS IAM Requirements
- Create IAM user directly via IAM (not SMTP user upgrade)
- Required permission: `ses:SendEmail`, `ses:SendRawEmail`, `ses:GetAccount`
- Make sure domain and email addresses are verified in SES

> [!warning]
> SES Sandbox mode only allows sending to verified emails. Request production access for bulk sending.
