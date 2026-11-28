---
title: "Proposal"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LabelVoice – Vietnamese Food Label Reader

## A mobile-first label reader with an AWS serverless backend

### 1. Executive Summary

Small print on food packaging can make ingredient lists and nutrition information difficult to read, especially for older adults and others who struggle with fine print. LabelVoice is an installable, mobile-first progressive web app (PWA) that presents label information in large text and reads it aloud in Vietnamese.

Users can scan or enter a barcode to look up a product in Open Food Facts, or photograph the label to recognize text directly on their device. When the lookup returns incomplete data or no match, users can still read the packaging itself and review or correct the recognized text. LabelVoice shows the source and evidence status of each field, including missing data, conflicting records, and unverified text recognized from a photo. Combining the two ways to read a label reduces dependence on the coverage of a single product database.

Amazon API Gateway and AWS Lambda serve the app, handle product lookups, and support optional cloud speech. Amazon DynamoDB caches results and tracks request quotas. AWS IAM scopes execution permissions, Amazon CloudWatch collects logs, and AWS CDK and CloudFormation define and deploy the infrastructure. The serverless design can scale with traffic, while caching reduces calls to external services.

---

### 2. Problem and Solution

#### The Problem

Ingredients, nutrition information, and warnings are often printed in small text or on curved, reflective packaging. A barcode lookup can make the information easier to find, but the online record may omit fields or differ from the package in front of the user. Users need to see where each piece of information came from and when to check the label again.

#### The Solution

1. **Look up a barcode.** Users can scan with the camera or enter a code manually. When Open Food Facts is enabled, the app shows available fields such as ingredients, nutrition, and allergen information recorded on the label.
2. **Read the package itself.** When a lookup is incomplete, users can capture or select a photo, crop to the relevant area, and review or correct the Vietnamese OCR output. The device processes the photo locally. The app marks the recognized text as unverified and keeps it separate from the source record.
3. **Check the source and listen.** The reader defaults to large text and slow speech. It highlights missing or conflicting data, and users can listen to individual fields and adjust playback speed.

The app also supports side-by-side product comparison with source information for each field. Users can enable a local history of recent barcodes or export a text summary of the displayed information.

#### Benefits and Evaluation

- **Accessibility.** Large text and Vietnamese speech help users find and read key label information independently. Evaluate task completion, time on task, and assistance needed in user sessions.
- **Coverage when online records are incomplete.** Measure how often barcode lookup returns a matching product and how often users can recover the information they need from a label photo.
- **Clarity of information.** Check whether users can identify the source of a field and recognize unverified or conflicting data. Measure lookup latency and OCR time separately on test devices.

* **Cost efficiency**

  * Estimated AWS infra cost: **$27.91/month** → **$334.92/12 months**.
  * Implementation effort: **592 hours** total, ≈ **$637.12** in team cost (Solution Architect + Software Engineer + AI Engineer).

---

### 3. Solution Architecture

LabelVoice splits processing between the browser and a serverless backend. The diagram shows product lookup, on-device OCR, and speech playback, along with the production design and the isolated trial environment.

![LabelVoice architecture](/images/2-Proposal/labelvoice-architecture.jpg)

- **Browser.** The PWA decodes barcodes using BarcodeDetector or ZXing and recognizes Vietnamese text with Tesseract.js. Once loaded, the service worker can reuse the cached app shell and OCR assets offline. Product lookup requires a network connection.
- **API and data.** Amazon API Gateway routes traffic to three AWS Lambda functions for the web app and health checks, product lookup, and speech. The lookup function checks the DynamoDB cache by product code (GTIN) before calling Open Food Facts. DynamoDB also stores quota counters and applies expiration times to temporary records.
- **Speech.** When cloud speech is disabled, the browser uses an available Vietnamese device voice. If cloud speech is configured, asking the app to read a product result can send the selected text through `POST /v1/speech`. AWS Lambda checks the quota and calls Google Cloud Text-to-Speech using an API key read from AWS Secrets Manager.
- **Access and monitoring.** AWS IAM grants permissions through separate execution roles. Amazon CloudWatch collects API access logs and Lambda logs to help track errors and throttled requests.
- **Deployment.** AWS CDK defines separate CloudFormation stacks for production and the trial. The trial uses synthetic data and Amazon S3 for its temporary Lambda code package. The repository defines the production design. Its running state requires verification in the target environment.

---

### 4. Technical Implementation

#### Implementation Workstreams

- **On-device reading.** Build the PWA around barcode scanning and reading text from a photo. Keep manual barcode entry available when the user denies camera permission or scanning fails.
- **Lookup and evidence display.** Validate GTINs, integrate Open Food Facts, cache results, and display source and evidence state per field. Show declared allergens and possible traces separately when the source supplies both.
- **OCR and speech.** Let users select a text region, review recognition output, read individual fields aloud, and adjust playback speed. Verify fallback to the device voice when cloud speech is unavailable.
- **Infrastructure and testing.** Check CDK configuration, API routing, IAM permissions, and quotas. Use synthetic data for trial checks, then validate the camera, OCR, Vietnamese voice, and PWA installation on physical phones.

#### Technical Requirements

- Use HTTPS for phone trials. Verify camera permissions, PWA installation, and Vietnamese voice availability on the target browsers.
- Before activating Open Food Facts in production, verify provider configuration, the project contact email, attribution, and data-use requirements.
- For optional Google Cloud Text-to-Speech, configure the key on the server and disclose when a playback action sends the selected text to the provider.

---

### 5. Planned Timeline and Milestones

The proposed **12-week** schedule has six phases covering implementation and validation.

| Period | Milestone |
| --- | --- |
| Weeks 1–2 | Define the target users, core label-reading flow, and accessibility evaluation criteria. |
| Weeks 3–4 | Build the PWA and implement manual and camera-based barcode lookup. |
| Weeks 5–6 | Integrate Open Food Facts and display the source and evidence state of individual fields. |
| Weeks 7–8 | Complete the label-photo flow, OCR review, speech playback, and options for incomplete lookups. |
| Weeks 9–10 | Check the AWS trial stack with synthetic data, including routing, caching, quotas, and logging. |
| Weeks 11–12 | Validate on physical phones and with target users, review production prerequisites, and hand over operating instructions. |

---

### 6. Budget Estimation

#### Infrastructure Costs (per month)

### Infrastructure Costs

| Service             | Monthly Cost (USD) | 12-Month Cost (USD) |
|---------------------|--------------------|----------------------|
| Amazon S3           | $1.80              | $21.60              |
| Amazon API Gateway  | $0.05              | $0.60               |
| Amazon DynamoDB     | $4.02              | $48.24              |
| AWS Secrets Manager | $1.08              | $12.96              |
| Amazon Route 53     | $2.04              | $24.48              |
| Amazon Cognito      | $1.00              | $12.00              |
| AWS Amplify         | $16.25             | $195.00             |
| Amazon CloudWatch   | $0.53              | $6.36               |
| Amazon Bedrock      | $1.13              | $13.56              |
| Amazon Lambda       | $0.01              | $0.12               |
| **Total**           | **$27.91/month**   | **$334.92/12 months** |

[AWS Pricing Calculator](https://calculator.aws/#/estimate?id=6af211cf355aa8c5fdea086c5c93f422e7345f19)
### Implementation Team Cost

| Role               | Hourly Rate (USD) |
|--------------------|-------------------|
| Solution Architect | $2.30/hour        |
| Software Engineer  | $0.70/hour        |
| AI Engineer        | $0.70/hour        |

**Total estimated project effort:** 592 hours → ≈ **$637.12 USD**.

---

### 7. Risk Assessment

| Risk | Mitigation |
| --- | --- |
| Blur, glare, or curved packaging causes OCR errors. | Let users recrop, retake the photo, or edit the text. Keep OCR output marked as unverified. |
| Open Food Facts has missing information or differs from the physical label. | Show source and evidence state per field. Identify missing or conflicting data and let users read the physical label from a photo. |
| The browser denies camera access or lacks a Vietnamese voice. | Keep manual entry and large text available. Verify the camera and voice on physical devices and offer cloud speech when configured. |
| External providers are slow, unavailable, or rate-limited. | Use caching, request limits, and CloudWatch logs. Offer the label-photo flow when lookup is unavailable. |
| Cloud speech sends text to an external provider. | Process the photo on the device, disclose the transfer at playback, and send only the text to be read. Keep the provider key on the server. |

---

### 8. Expected Outcomes

- **User outcome.** Older adults and others who struggle with small print can independently look up label details, read them in large text or listen in Vietnamese, and tell when to check the package.
- **Technical outcome.** The PWA supports barcode lookup and Vietnamese OCR, with a path to read the label when online data is incomplete. CDK defines separate AWS production and trial configurations with scoped permissions, request quotas, and logging.
- **Validation outcome.** Physical-phone and user trials capture task completion, OCR quality, and speech intelligibility before assessing rollout readiness.

#### Technical References

- [LabelVoice source code and deployment guide](https://github.com/nhanhqq/LabelVoice)
- [PWA feature scope](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)
- [AWS service inventory and architecture roles](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)
- [Phone and product validation plan](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)
