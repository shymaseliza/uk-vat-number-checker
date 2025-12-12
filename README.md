# UK VAT Number Checker
> A simple and reliable tool to validate UK VAT numbers in bulk using official UK tax data. It helps businesses and developers quickly confirm VAT registration details, reducing manual checks and compliance risks.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>uk-vat-number-checker</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project checks whether one or more UK VAT numbers are valid by querying the official UK VAT checking service.
It solves the problem of manual VAT verification and inconsistent data sources by providing a structured, automated response.
It’s designed for developers, finance teams, and businesses that need fast, repeatable VAT validation.

### Reliable UK VAT Validation
- Validates single or multiple UK VAT numbers in one run
- Uses authoritative UK government VAT records
- Returns structured, machine-readable results
- Suitable for automation and backend integrations

## Features
| Feature | Description |
|----------|-------------|
| Bulk VAT Checking | Validate multiple UK VAT numbers in a single execution. |
| Official Data Source | Uses authoritative UK VAT records for accuracy. |
| Structured Output | Returns clean JSON-style results for easy processing. |
| Business Details | Provides registered business name and address when available. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| vatId | The UK VAT number that was checked. |
| isValid | Boolean flag indicating VAT validity. |
| businessName | Registered business name linked to the VAT number. |
| checkedAt | ISO timestamp of when the check was performed. |
| address | Registered business address from VAT records. |

---
## Example Output

    [
      {
        "vatId": "GB220430231",
        "isValid": true,
        "businessName": "TESCO PLC",
        "checkedAt": "2025-03-28T13:33:56.267Z",
        "address": "CIRRUS A SHIRE PARK KESTREL WAY WELWYN GARDEN CITY AL7 1GA GB"
      }
    ]

---
## Directory Structure Tree

    UK VAT number checker/
    ├── src/
    │   ├── index.js
    │   ├── validators/
    │   │   └── vatChecker.js
    │   ├── services/
    │   │   └── ukVatService.js
    │   ├── utils/
    │   │   └── dateFormatter.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Finance teams** use it to verify supplier VAT numbers, so they can ensure tax compliance.
- **E-commerce platforms** use it to validate merchant VAT details, so they can prevent fraud.
- **Developers** use it in backend systems to automate VAT checks, reducing manual workflows.
- **Accountants** use it to confirm client VAT registration, improving audit accuracy.

---
## FAQs
**Can I check multiple VAT numbers at once?**
Yes, the tool accepts an array of UK VAT numbers and processes them in a single run, returning results for each entry.

**Does it return business details for valid VAT numbers?**
When available, the response includes the registered business name and address associated with the VAT number.

**Is this suitable for production systems?**
Yes, it’s designed for automation and structured output, making it suitable for integration into production workflows.

**Are invalid VAT numbers included in the output?**
Yes, each VAT number is returned with a validity flag so you can clearly distinguish valid and invalid entries.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes multiple VAT numbers with an average response time under one second per request batch.

**Reliability Metric:** Maintains a high success rate when querying official UK VAT records under normal network conditions.

**Efficiency Metric:** Low overhead execution, suitable for lightweight server or serverless environments.

**Quality Metric:** High data accuracy due to reliance on authoritative VAT registration sources.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
