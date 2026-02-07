# SNS Bounce & Complaint Handling

## Callback URL
```
https://sub.YOUR_DOMAIN/mailer/callback
```

## AWS Setup

### Step 1: Create SNS Topic
1. Go to **AWS SNS → Topics → Create topic**
2. Type: Standard
3. Name: `mautic-ses-notifications`

### Step 2: Link SES to SNS
1. Go to **AWS SES → Verified Identities**
2. Select your domain
3. Go to **Notifications** tab
4. Set **Bounce** notifications → your SNS topic
5. Set **Complaint** notifications → your SNS topic

### Step 3: Create SNS Subscription
1. Go to your SNS topic → **Create subscription**
2. Protocol: **HTTPS**
3. Endpoint: `https://sub.YOUR_DOMAIN/mailer/callback`
4. Click **Create subscription**

### Step 4: Confirm Subscription
SNS sends a confirmation request to the callback URL. If it stays **Pending**:

> [!tip]
> Cloudflare may be blocking the SNS confirmation. Temporarily set the `hub` DNS record to **DNS Only** (grey cloud), confirm the subscription, then re-enable proxy.

## Don't use the Proxied (orange) A record For the Mautic if you are using the cloud flare

## Cloudflare WAF Rule
Prevent Cloudflare from corrupting SNS payloads:

1. **Cloudflare → Security → WAF → Custom Rules**
2. Create rule:
   - **Name:** Allow SNS Callback
   - **Field:** URI Path contains `/mailer/callback`
   - **Action:** Skip all remaining custom rules

## Troubleshooting

### "Invalid JSON Payload" in Mautic logs
Cloudflare is modifying the SNS request body. Apply the WAF rule above.

### "InvalidSignatureException" in Mautic logs
Usually means Cloudflare headers are interfering with AWS signature calculation, not a credentials issue (if credentials work for sending).
### Check logs
```bash
cd /opt/docker/mautic
docker compose exec mautic_web cat /var/www/html/var/logs/prod-$(date +%Y-%m-%d).php
```
