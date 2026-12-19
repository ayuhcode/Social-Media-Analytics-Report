# Social Media Analytics Report
This project analyzes the performance of social media posts across various platforms, with the aim to find the successful factors contributing to the growth and efficiency of social activity of the agency.

The dataset is used from the web available in [Xom Dataset](https://dataset.xomdata.com/datasets/schema/social_media).
## Data information
* Time: 01/01/2024 to 01/05/2025
* Dimension: 5,000 rows and 24 columns
* Platform coverage: Facebook, YouTube, TikTok, X.Com, LinkedIn and Instagram
* Region coverage: India, USA, UK, Brazil, Japan, Australia, Canada and Germany
## Analytical questions
1. Which platform delivers the highest engagement & traffic efficiency, and how should we reallocate our channel budget next quarter?
2. Which content formats (Video, Carousel, Image, Text) drive actual click-through rates (CTR) versus passive 'vanity' likes?
3. Which geographic regions show disproportionately high organic engagement and clicks, signaling an untapped growth opportunity?
4. How far above or below platform benchmarks are our company performing, and what separates top 20%-performing posts from the bottom 20%?


## Project structure
```
Social Media Analytics Report/
├── social_media_analytics_report.Report/                   # Contains the metadata for custom visuals report
├── social_media_analytics_report.SemanticModel/            # Contains the metadata for the semantic model of the project
├── social_media_analytics_report.pbip                      # Analytics dashboard in .pbip, edible in VS Code
└── social_media_analytics_report.pbix                      # Analytics dashboard in .pbix, downloadable
```
## Insights
![Dashboard preview](images/fig2.PNG)
### Platform efficiency
* Instagram is the most engagement-efficient platform, while TikTok is the most click-efficient platform. Overall, TikTok * performs the best efficiency in both metrics. 
* TikTok dominates almost the entire click metrics of the agency.
### CTR & Conversions
* Video and Live Stream are the only formats that converse actual CTR from passive like.
* Customer Story contents are the safest content category to post in either format. Livestreams about Event/Webinar, which include direct links or time-limited privileges, drive the highest conversion. For video formats, the Entertainment contents, which involve fast-content consumption.
* Sponsored Live Stream contents, which include continuous, direct CTA or live customer engagement records a significantly higher CTR.
* Live Stream performance exhibits clear quarterly cyclicality, surging sharply in Q2 and Q4 2024 to align with seasonal campaign and event cycles.
### Organic content by countries
* Brazil and Japan show the highest disproportionality rate, signalling an opportunity to promote organic contents.
* Organic content in Japan generates the best click efficiency if they feature content about Event/Webinar or Product Promotion, posted during morning and afternoon, and focus on increasing post impressions in Q4.
* Organic content in Brazil generates the best click efficiency if they feature content about Entertainment, posted during the afternoon, and focus on increasing post impressions in Q3.
### Performance benchmarking
* The fluctuation of engagement rate of all platforms aligns with the seasonal fluctuation of CTR, highlighting a seasonal scale trend.
* The high impact of the hashtag #SaaSLaunch indicates the growing attention of customers to the SaaS industry and content.
* The high engagement rate to Customer Story and Educational contents aligns with the attention to SaaS service, showing that customers are highly intentional about jobs or self-learning in this industry.