# Motor Survey Report Generator

A single-file web app for licensed insurance surveyors and loss assessors in India. It turns claim documents and assessment figures into a print-ready motor survey report, assessment sheet and fee bill. There is nothing to install and no server.

![Claim overview screen](docs/screenshot.png)

## What it makes

- **Motor Survey Report** with policy, vehicle, driver, accident and document-validity sections
- **Assessment Sheet** for labour and spares, with depreciation, GST and salvage
- **Spot Survey Report**
- **Vehicle Valuation Report**
- **Settlement comparison** of repair, net of salvage (NOS), constructive total loss (CTL) and other modes
- **Fee Bill** with a list of Indian general insurers
- **Photo Sheet** exported as a PDF, with optional seal and signature line

It can also read an RC, driving licence, policy, permit, fitness certificate, estimate or invoice and fill in the form. This optional feature uses your own Anthropic or Google Gemini API key.

## Get started

Try the [live demo](https://8e38-eab1.github.io/Survey-Report-Generator/survey-report-generator.html), or run it offline:

1. Download `survey-report-generator.html`.
2. Open it in a current version of Chrome or Edge.
3. Click **Your details** at the bottom left. Enter your name, licence, address and bank details, and add your signature image.
4. Click **Start survey** and fill in the claim.
5. Click **Generate & print report**. Use default margins and turn off the browser's own headers and footers.

To read documents automatically, open **API settings** and enter your key.

## Privacy

- Your details, API keys and saved reports stay in your browser on your computer. This project has no server and collects nothing.
- If you use automatic reading or AI polish, the documents or text you submit go to the provider you choose (Anthropic or Google), under that provider's terms.
- The overview screen may look up a vehicle picture on Wikipedia by make and model.
- Browser storage can be cleared by accident. Use **Backup & restore** regularly. Backups leave out your details and API keys, so keep a copy of those yourself.
- On a shared computer, clear your API key when you finish.

## Before you rely on it

Check every figure and every automatically read field against the original documents. The surveyor who signs a report is responsible for it. This project is independent and is not affiliated with IRDAI, IIISLA, any insurer or any vehicle maker.

## Contributing

Bug reports and improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[MIT](LICENSE). The bundled libraries, fonts and icons keep their own licences (JSZip and pako: MIT; Lucide: ISC; fonts: SIL Open Font License). Their notices are inside the HTML file.
