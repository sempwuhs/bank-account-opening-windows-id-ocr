# Windows .NET ID OCR project: Bank Account Opening Liveness Check with the FaceOnLive SDK

Add passive liveness and face matching to a bank or fintech account-opening flow.

Start here if you need bank account opening liveness check in a Windows (.NET ID OCR) app. It wires the FaceOnLive SDK into a simple capture flow you can extend.

## Key features

- Digital account opening for banks and neobanks
- Passive liveness with no extra user actions
- Audit-friendly match scores for compliance review
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows), written in C#
- Includes a browser capture page in `frontend/` and a backend in C#

## Getting started

1. Download the SDK files from [ID-Card-Passport-Recognition-SDK-Windows releases](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows).
4. Start the on-premise SDK service on port 8082, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Flat surfaces and even lighting give cleaner MRZ and OCR reads.

## What you need

- .NET SDK
- Windows 10 or Windows 11
- The FaceOnLive ID Card and Passport package

## Where this fits

Account opening rules differ by country and by institution. Keep the liveness decision on the server and store only the outcome your compliance team needs, not raw images.

## Security and privacy

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## What's inside

```
bank-account-opening-windows-id-ocr/
├── README.md
├── .gitignore
├── Program.cs
├── Controllers/VerifyController.cs
├── Services/DocumentReader.cs
├── BankAccountOpeningLiveness.csproj
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## See also

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Contributing

Corrections and small fixes are welcome. For SDK licensing questions, use the contact details in the organization profile.
