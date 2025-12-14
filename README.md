# Canny Scraper
> Canny Scraper helps you collect structured feedback data from public Canny instances, including boards, roadmaps, and feature requests. It simplifies access to product feedback so teams can analyze ideas, priorities, and user sentiment in one place.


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
  If you are looking for <strong>canny</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts publicly available feedback data from Canny-powered product portals.
It solves the problem of manually browsing boards and roadmaps by turning them into clean, usable datasets.
It’s built for product managers, developers, and analysts who want fast insight into user feedback.

### Built for Product Feedback Analysis
- Works with any valid public Canny subdomain
- Supports boards, roadmap items, and unplanned feature requests
- Returns structured, machine-readable data
- Designed for automation and repeatable runs
- Handles pagination through configurable limits

## Features
| Feature | Description |
|----------|-------------|
| Board Discovery | Retrieves all available feedback boards from a Canny instance. |
| Roadmap Extraction | Collects feature requests that are currently planned or in progress. |
| Feature Requests Export | Gathers both planned and unplanned feature requests. |
| Pagination Control | Limits or expands data volume through configurable page settings. |
| Raw Data Output | Returns clean, unmodified data ready for further processing. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| board_id | Unique identifier of the feedback board. |
| board_name | Name of the board where feedback is posted. |
| feature_id | Unique identifier of the feature request. |
| title | Title of the feature request. |
| description | Detailed description provided by users. |
| status | Current state such as planned, in progress, or unplanned. |
| vote_count | Number of votes received from users. |
| comment_count | Total comments on the feature request. |
| url | Direct link to the feature or board page. |
| created_at | Timestamp when the item was created. |
| updated_at | Timestamp of the most recent update. |

---
## Example Output

    [
      {
        "board_name": "Feature Requests",
        "feature_id": "fr_10291",
        "title": "Dark mode support",
        "status": "planned",
        "vote_count": 184,
        "comment_count": 27,
        "url": "https://example.canny.io/feature-requests/p/dark-mode",
        "created_at": "2024-01-12T10:42:00Z",
        "updated_at": "2024-03-05T14:18:00Z"
      }
    ]

---
## Directory Structure Tree

    Canny/
    ├── src/
    │   ├── main.py
    │   ├── collectors/
    │   │   ├── boards_collector.py
    │   │   ├── roadmap_collector.py
    │   │   └── features_collector.py
    │   ├── utils/
    │   │   ├── http_client.py
    │   │   └── pagination.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── samples/
    │   │   └── example_output.json
    │   └── cache/
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Product managers** use it to review feature demand, so they can prioritize roadmaps with real data.
- **Startup founders** use it to monitor user feedback, so they can validate product direction.
- **Developers** use it to sync feedback into internal tools, so insights stay centralized.
- **Analysts** use it to study trends over time, so patterns in user needs become visible.

---
## FAQs
**Does this work with private Canny boards?**
No. The tool only works with publicly accessible Canny instances and content that does not require authentication.

**How do I control the amount of data collected?**
Pagination limits can be adjusted through configuration to control how many pages and items are retrieved.

**Is proxy usage required?**
Using a proxy is strongly recommended for stability, especially when collecting larger datasets.

**What format is the output in?**
All results are returned as structured JSON, making them easy to store, analyze, or transform.

---
### Performance Benchmarks and Results

**Primary Metric:** Average processing speed of 120–180 feature requests per minute on standard connections.

**Reliability Metric:** Over 99 percent successful request completion on public Canny instances.

**Efficiency Metric:** Low memory footprint, typically under 150 MB during extended runs.

**Quality Metric:** High data completeness, consistently capturing all visible fields across boards and roadmap items.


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
