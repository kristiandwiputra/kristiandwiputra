![Kristian Dwi Putra — Networking, Cloud Computing and Automation](./banner.png)

I'm **Kristian**, a D4 Internet Engineering Technology student at **Politeknik Negeri Lampung**, Indonesia. I like following data from a device to the application that uses it, whether it's a GPS reading sent over MQTT or a Telegram message routed through n8n.

[![Portfolio](https://img.shields.io/badge/Portfolio-2455E8?style=for-the-badge)](https://kristiandwiputra.github.io/) [![Download CV English](https://img.shields.io/badge/Download_CV-EN-006660?style=for-the-badge)](https://kristiandwiputra.github.io/CV-Kristian-Dwi-Putra-EN.pdf) [![Unduh CV Indonesia](https://img.shields.io/badge/Unduh_CV-ID-006660?style=for-the-badge)](https://kristiandwiputra.github.io/CV-Kristian-Dwi-Putra-ID.pdf)

[LinkedIn](https://www.linkedin.com/in/kristiandwiputra/) · [Public repositories](https://github.com/kristiandwiputra?tab=repositories) · [Contribution graph](https://github.com/kristiandwiputra#contributions-activity-heading)

## Research & Publications

[![IC2IE 2026 co-author](https://img.shields.io/badge/IC2IE_2026-Co--author-087E8B?style=flat-square)](https://ieeexplore.ieee.org/document/11789346)

**[Label-Free Stability Evaluation of Anomaly-Candidate Prioritization in Web Server Access Logs](https://ieeexplore.ieee.org/document/11789346)**

9th International Conference of Computer and Informatics Engineering · Depok, Indonesia · 10 September 2026

Which web server requests should an analyst review first? In this paper, my co-authors and I examine how consistently potential anomalies are prioritized when access logs lack labels identifying normal and anomalous activity.

[Read on IEEE Xplore](https://ieeexplore.ieee.org/document/11789346) · [View the author certificate on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7537971293049073664/)

## Selected projects

### [PM-TRAVEL](https://github.com/kristiandwiputra/PM-TRAVEL) · Vehicle tracking and arrival estimates

A prototype for travel operators in Bandar Lampung. A GPS device records position and speed, then sends readings over GSM using MQTT. The server stores the readings and estimates when the vehicle will arrive.

**Explore the code** → [Device firmware](https://github.com/kristiandwiputra/PM-TRAVEL/tree/main/firmware) · [Backend](https://github.com/kristiandwiputra/PM-TRAVEL/tree/main/backend) · [ETA model](https://github.com/kristiandwiputra/PM-TRAVEL/tree/main/ml) · [Dashboard](https://github.com/kristiandwiputra/PM-TRAVEL/tree/main/frontend)

### [AntiKopas / Turnitin-OEM](https://github.com/sendiaryadita/Turnitin-OEM) · Document similarity analysis

A team project built with React and Django REST Framework. Users can upload a document, review similarity results, revisit earlier analyses and download a PDF report.

<details>
<summary>AntiKopas · How a document becomes a report</summary>

```mermaid
flowchart LR
    A[React upload form] --> B[Django REST API]
    B --> C[Similarity analysis]
    C --> D[Analysis results]
    D --> E[History in React]
    D --> F[PDF report]
```

To follow the same document through the application, upload a sample, open the result from history and compare the document title and similarity results with the downloaded PDF.

</details>

### [Lab notebooks](https://github.com/kristiandwiputra/lab9) · Jupyter

Coursework organized by lab week. Browse [week 9](https://github.com/kristiandwiputra/lab9/tree/main/Minggu9) or [week 10](https://github.com/kristiandwiputra/lab9/tree/main/Minggu10).

## Tools I use

![Cisco](https://img.shields.io/badge/Cisco-102843?style=flat-square&logo=cisco&logoColor=52D7FF)
![Linux](https://img.shields.io/badge/Linux-102843?style=flat-square&logo=linux&logoColor=white)
![Python](https://img.shields.io/badge/Python-102843?style=flat-square&logo=python&logoColor=FFD43B)
![Docker](https://img.shields.io/badge/Docker-102843?style=flat-square&logo=docker&logoColor=52D7FF)
![n8n](https://img.shields.io/badge/n8n-102843?style=flat-square&logo=n8n&logoColor=FF8498)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-102843?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-102843?style=flat-square&logo=react&logoColor=61DAFB)
![Django](https://img.shields.io/badge/Django-102843?style=flat-square&logo=django&logoColor=66E5B4)
![MQTT](https://img.shields.io/badge/MQTT-102843?style=flat-square&logo=mqtt&logoColor=white)
![Git](https://img.shields.io/badge/Git-102843?style=flat-square&logo=git&logoColor=FF946F)
![Jupyter](https://img.shields.io/badge/Jupyter-102843?style=flat-square&logo=jupyter&logoColor=FF946F)

## Lab notes

| Area | What I practiced | How I checked the result |
| --- | --- | --- |
| Networking | Configured router and switch interfaces in Cisco Modeling Labs | Tested reachability between devices with ping |
| AWS | Scheduled EC2 shutdowns with EventBridge and Lambda | Checked the instance state after the scheduled run |
| Storage | Restored an EBS snapshot to a new Linux volume | Mounted the volume and compared the recovered file contents |
| Automation | Connected Telegram to Google Gemini with n8n and PostgreSQL | Sent test messages through the bot and checked its replies |

<details>
<summary>Lab walkthroughs · Cisco, AWS, n8n and fiber optics</summary>

### Cisco Modeling Labs — checking connectivity

I mapped the interface names in the lab guide to the interfaces available on the virtual devices. For example, the guide’s `GigabitEthernet0/0/0` corresponded to `Ethernet0/0` in my IOL topology. I checked interface status before testing reachability with ping. A successful ping confirms that the target responded, but it does not identify the route taken.

### AWS — testing recovery and scheduled shutdowns

- **Storage recovery.** I took an EBS snapshot, restored it to a second volume and mounted both volumes separately. The original directory was empty after deletion. Reading `/mnt/data-store2/file.txt` from the restored volume returned `some text has been written`. Checking the contents confirmed that the snapshot preserved the file.
- **Scheduled shutdown.** An EventBridge schedule invoked a Python Lambda function to stop a lab EC2 instance. I checked the instance state in EC2 and confirmed that it reached `stopped`.

### n8n — tracing a Telegram message

A Telegram message reached my local n8n workflow through a Cloudflare Tunnel. The AI Agent used Gemini to generate a reply and PostgreSQL for conversation memory. I checked the workflow execution and the reply in Telegram. To test memory separately, send a follow-up question that depends on the previous message in the same chat.

### Fiber optics — estimating loss on an FTTH link

**Worked example.** For a 10 km link, I added 3.5 dB of fiber loss, 17 dB for a 1:32 splitter, 1.2 dB for connectors and 0.6 dB for splices. The estimated loss is **22.3 dB**. Allowing a further 3 dB for future changes brings the required budget to **25.3 dB**. These figures illustrate a calculation. Actual link loss requires a field measurement.

</details>

## Education

**Politeknik Negeri Lampung** · September 2024 – Present  
Applied bachelor's program (D-IV) in Internet Engineering Technology

<details>
<summary>Earlier education in Bandar Lampung, Indonesia</summary>

| School | Years attended | Duration | School address |
| --- | --- | --- | --- |
| SMK Negeri 1 Bandar Lampung | 2021–2024 | 3 years | Jl. Pulau Morotai No. 33, Jagabaya III, Kec. Way Halim, Kota Bandar Lampung, Lampung 35122 |
| SMP Xaverius 4 Bandar Lampung | 2018–2021 | 3 years | Jl. Griya Fantasi No. 62, Way Halim Permai, Kec. Way Halim, Kota Bandar Lampung, Lampung 35133 |
| SD Sejahtera | 2012–2018 | 6 years | Jl. Tirtaria No. 28, Way Kandis, Kec. Tanjung Senang, Kota Bandar Lampung, Lampung 35131 |

</details>

## Credentials & training

[![MikroTik Certified Network Associate](https://img.shields.io/badge/MikroTik-MTCNA-087E8B?style=flat-square)](https://www.linkedin.com/in/kristiandwiputra/details/certifications/)
![AWS Academy](https://img.shields.io/badge/AWS_Academy-Cloud_Foundations-B85C00?style=flat-square)
![Red Hat](https://img.shields.io/badge/Red_Hat-OpenStack_CL110-A32731?style=flat-square)
![Cisco](https://img.shields.io/badge/Cisco-Introduction_to_Networks-155B88?style=flat-square)

[View credentials and training on LinkedIn](https://www.linkedin.com/in/kristiandwiputra/details/certifications/)

## GitHub activity

![GitHub statistics](https://github-readme-stats.vercel.app/api?username=kristiandwiputra&show_icons=true&hide_rank=true&hide=stars,prs&card_width=350&theme=tokyonight&hide_border=true)
![Most used languages](https://github-readme-stats.vercel.app/api/top-langs/?username=kristiandwiputra&layout=compact&card_width=390&theme=tokyonight&hide_border=true)
![Contribution streak](https://streak-stats.demolab.com/?user=kristiandwiputra&hide_total_contributions=true&theme=tokyonight&hide_border=true)

[![Animated contribution calendar, December 2025 to December 2026](./activity.svg)](https://github.com/kristiandwiputra#contributions-activity-heading)

I'm interested in internship opportunities in networking, cloud operations and IT infrastructure. [Connect with me on LinkedIn](https://www.linkedin.com/in/kristiandwiputra/).

