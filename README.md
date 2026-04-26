# Text to Speech with AWS Polly and Comprehend

A .NET 9 ASP.NET Core web application that converts text to speech using AWS Polly and detects the input language using AWS Comprehend. Type text in any supported language, and the app identifies the language, selects the appropriate Polly voice, and plays back the audio — revealing which Polly voice performed the conversion.

This project was built as a learning exercise and later deployed on AWS with a highly available architecture using ALB, ASG, and EC2. See the deployment repo here: [texttospeech-aws](https://github.com/Uttkarshtiwari55/texttospeech1-aws)

---

## How It Works

1. User types text in any language into the text area
2. App sends the text to AWS Comprehend which detects the language
3. App maps the detected language to the appropriate AWS Polly voice
4. Polly synthesizes the text into speech and returns audio
5. App displays the detected language and Polly voice name, and plays the audio back

---

## Tech Stack

- .NET 9 ASP.NET Core (Razor Pages)
- AWS Polly — neural text-to-speech
- AWS Comprehend — language detection
- AWS API Gateway — REST API endpoint
- JavaScript Fetch API — client side API calls
- HTML / CSS / Bootstrap

---

## Supported Languages

Any language supported by both AWS Comprehend and AWS Polly — including English, Hindi, Japanese, French, German, Spanish, Arabic, Portuguese and more.

---

## Running Locally

This app depends on AWS Polly and Comprehend via an API Gateway endpoint. To run it yourself:

**Step 1 — Create an API Gateway + Lambda function on AWS**
- Create a Lambda function that calls `Amazon.Polly.AmazonPollyClient` and `Amazon.Comprehend.AmazonComprehendClient`
- Expose it via API Gateway as a POST endpoint
- Note your API Gateway invoke URL

**Step 2 — Update the API endpoint in the code**
- Open `Pages/Index.cshtml`
- Find the fetch call near the bottom of the file
- Replace the existing URL with your own API Gateway URL:

```javascript
fetch("https://YOUR-API-ID.execute-api.YOUR-REGION.amazonaws.com/YOUR-STAGE/TextToSpeechConverter", {
```

**Step 3 — Run the app**
- Open `texttospeechaws.sln` in Visual Studio 2022
- Press F5 or click Run
- App opens in browser on localhost

**IAM permissions required for Lambda:**
- `AmazonPollyFullAccess`
- `ComprehendFullAccess`

---

## Project Structure

```
|-- Pages/
|   |-- Index.cshtml        -- main UI and JavaScript fetch call
|   |-- Index.cshtml.cs     -- page model
|   |-- Shared/
|       |-- _Layout.cshtml  -- base layout
|-- wwwroot/
|   |-- css/                -- stylesheets
|   |-- js/                 -- scripts
|-- Program.cs              -- app entry point
|-- appsettings.json        -- app configuration
```

---

## Deployment

This app was deployed on AWS with a highly available infrastructure — Application Load Balancer, Auto Scaling Group across 2 Availability Zones, EC2 instances with automated deployment via User Data scripts, and IAM role-based authentication.

Full deployment guide and architecture: [texttospeech-aws](https://github.com/Uttkarshtiwari55/texttospeech1-aws)

---

## About

**Uttkarsh**
AWS Solutions Architect Associate (In Progress) · CSE Student · Cloud and Infrastructure Enthusiast
