# Shared Application Credentials & Global Payment Gateways

## Global Live PayPal API Credentials
Use the following official live PayPal credentials for international checkout and payments across all applications:

- **PayPal Client ID**: `Afh7lkYJTdfKQMBPlXqlzvcwyhF3lKBNFYheQbn7soKlIf5np8TCPPnlKicNt2rV7Ux7QDZ-ddBBzZEJ`
- **PayPal Client Secret**: `EFjX5g9cdEmPIQ5j86CEbbD7wpGkkLcEoms0CngiCpCxwijIuiUMKdqhy5t-doZzXEC3tFvyMxgiV0Mx`
- **Environment**: `LIVE` / `PRODUCTION`
- **Supported Payment Methods**: PayPal Wallet, International Credit/Debit Cards, Pay in 4, Venmo

## AI API Engine Endpoint & Credentials
- **Endpoint**: `https://ai.saravanajagan.com/v1/prompt` (Internal VPS Bridge: `http://172.17.0.1:3847/v1/prompt`)
- **X-API-Key**: `4ea70792a5a65531bfa8e63a067080a3f594d01598df2eca`
- **Default Model**: `Gemini 3.5 Flash (Low)`

## Amazon SES (Simple Email Service) Outbound SMTP Relay
- **Primary Region:** `ap-southeast-2` (Asia Pacific - Sydney)
- **SMTP Host:** `email-smtp.ap-southeast-2.amazonaws.com`
- **SMTP Port:** `587` (STARTTLS) / `465` (SSL/TLS)
- **IAM User:** `ses-smtp-user.20260902-190325`
- **SMTP Username:** `AKIAVUI4QK4BL2IRGEUE`
- **SMTP Password:** `BM48GHPXkGk6e69heL5s/bqU9Aedy/OdBf0vp8rdVtj9`
- **Verified Domain:** `cloudcrafts.net` (DKIM, SPF, DMARC configured)
- **Notification / Admin Email:** `saravanajagan@gmail.com`
- **Mail Server URL:** `https://mail.cloudcrafts.net`

## WhatsApp Notification Gateway
- **Live URL**: `https://notification.cloudcrafts.net` (`go-whatsapp-web-multidevice`)
- **Retired Stack**: Chatwoot CRM (`support.cloudcrafts.net`) and Evolution API v2 (`wa.cloudcrafts.net`) have been retired and removed.
- **Auth**: HTTP Basic Auth (`APP_BASIC_AUTH` in `/srv/apps/notification.cloudcrafts.net/src/.env` on the VPS — do not store credentials in Git).

## Google Ads Account & Credentials
- **Google Ads Customer ID**: `607-194-5419` (unhyphenated: `6071945419`)
- **API Config File**: `google-ads.yaml`
- **Developer Token**: Pending
- **OAuth Client ID & Secret**: Pending
- **OAuth Refresh Token**: Pending

