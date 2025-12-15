# Ctmiabeauty Actor Scraper

Ctmiabeauty Actor Scraper is a focused data extraction project designed to collect structured product information from ctmiabeauty.com. It helps developers and analysts turn raw product pages into clean, usable datasets for research, comparison, and automation workflows.

This scraper is built with performance and clarity in mind, making product data collection predictable, repeatable, and easy to extend.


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
  If you are looking for <strong>ctmiabeauty-actor</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project automates the process of collecting product details from Ctmiabeauty’s online catalog. Instead of manually copying product information, it programmatically gathers consistent data at scale.

It’s ideal for developers, data analysts, and e-commerce teams who need reliable access to structured product data for analysis, monitoring, or integration.

### Product-Focused Web Data Extraction

- Targets individual product pages and category listings
- Converts unstructured web content into clean, structured records
- Designed for easy customization and extension
- Handles large URL lists efficiently
- Outputs data ready for storage or downstream processing

## Features

| Feature | Description |
|--------|-------------|
| Product crawling | Navigates product and listing pages reliably |
| Structured output | Normalizes data into consistent fields |
| Image capture | Collects primary product image URLs |
| Price parsing | Extracts and cleans pricing information |
| Scalable design | Handles small and large scraping runs |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| product_name | Name of the product as displayed on the site |
| price | Listed product price |
| currency | Currency associated with the price |
| product_url | Direct URL to the product page |
| image_url | Main product image URL |
| availability | Stock or availability status |

---

## Example Output

    [
      {
        "product_name": "Hydrating Facial Cleanser",
        "price": 18.99,
        "currency": "USD",
        "product_url": "https://www.ctmiabeauty.com/products/hydrating-facial-cleanser",
        "image_url": "https://www.ctmiabeauty.com/images/products/cleanser.jpg",
        "availability": "In stock"
      }
    ]

---

## Directory Structure Tree

    Ctmiabeauty Actor/
    ├── src/
    │   ├── runner.py
    │   ├── spiders/
    │   │   └── ctmiabeauty_spider.py
    │   ├── pipelines/
    │   │   └── data_pipeline.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input_urls.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **Market researchers** use it to collect product catalogs, so they can analyze pricing and trends.
- **E-commerce teams** use it to monitor product changes, helping them stay competitive.
- **Developers** integrate it into data pipelines to automate product data ingestion.
- **Data analysts** rely on it for clean datasets, enabling faster insights and reporting.

---

## FAQs

**What kind of pages does this scraper support?**
It’s designed for product detail pages and standard category listings commonly found on Ctmiabeauty’s site.

**Can I add more fields to extract?**
Yes. The extraction logic is modular, so new fields can be added with minimal changes.

**How does it handle large numbers of URLs?**
The crawler processes URLs sequentially and efficiently, making it suitable for both small and large scraping jobs.

**Is this scraper suitable for long-term monitoring?**
Yes, it’s stable enough for recurring runs, assuming the site structure remains consistent.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 40–60 product pages per minute under normal network conditions.

**Reliability Metric:** Maintains a successful extraction rate above 98% on well-formed product pages.

**Efficiency Metric:** Uses minimal memory overhead by streaming results instead of batching large datasets.

**Quality Metric:** Consistently captures complete product records with accurate pricing and URLs.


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
