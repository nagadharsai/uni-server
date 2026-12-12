<div>
<a href="https://cyrusgroupinnovations.com"><img src="https://github.com/frozzel/frozzel/blob/63a9fc8f1afe7447e8074be5e67a79bfa6c3c591/Black%20Playful%20Animated%20Welcome%20Channel%20Youtube%20Intro%20Video.gif" align="center" width="100%"></a></div>

# Uni-Server: AI Content Automation

A Node.js server that runs social media and blogging for several brands on autopilot. On a schedule, it has GPT-4o write posts and articles, generates images with DALL·E 3 (and xAI as a second image model), and publishes everything to LinkedIn, Facebook, Instagram, X, Pinterest and HubSpot. It was built to run content for Cyrus Group Innovations, CGI Pro Painters and Cozy Throwie.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![OpenAI](https://img.shields.io/badge/GPT--4o_+_DALL·E_3-412991?style=flat-square&logo=openai&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white) ![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?style=flat-square&logo=hubspot&logoColor=white)

## How it works

```mermaid
flowchart LR
    CRON["node-cron schedules<br/>(per brand, per platform)"] --> GEN
    NEWS["News API<br/>trending topics"] --> GEN
    GEN["GPT-4o<br/>posts · captions · blog articles"] --> IMG["DALL·E 3 / xAI<br/>images"]
    IMG --> CDN["Cloudinary<br/>image hosting"]
    GEN --> PUB
    CDN --> PUB{"Publish"}
    PUB --> LI["LinkedIn"]
    PUB --> FB["Facebook"]
    PUB --> IG["Instagram"]
    PUB --> X["X / Twitter"]
    PUB --> PIN["Pinterest"]
    PUB --> HS["HubSpot blog"]
    GEN --> DB[("MongoDB<br/>blog posts")]
```

## What it does

- **Writes the content.** GPT-4o writes platform-specific posts, captions and full blog articles in each brand's voice. The News API supplies current topics so posts stay timely.
- **Makes the images.** DALL·E 3 generates artwork for each post, with xAI as an alternate image model. Images are hosted on Cloudinary so every platform can pull them.
- **Publishes everywhere.** Separate controllers handle LinkedIn, Facebook, Instagram, X, Pinterest and HubSpot, each with its own authentication and quirks: OAuth flows, LinkedIn token refresh, and different media-upload steps per platform.
- **Runs on a schedule.** `node-cron` jobs post at set times for each brand and platform, so content goes out with no one touching it.
- **Multi-brand.** One server, separate credentials and schedules for each business it posts for.

## API (main routes)

`/api/chatgpt` · `/api/hubspot` · `/api/linkedin` · `/api/facebook` · `/api/instagram` · `/api/twitter` · `/api/pinterest` · `/api/news` · `/api/cron` · plus brand routes `/api/cgipropainters` and `/api/cozythrowie`

## Run it locally

```bash
git clone https://github.com/frozzel/uni-server.git
cd uni-server
npm install
# create a .env file (see below)
npm start
```

Main environment variables: `OPENAI_API_KEY`, `GEMINI_API_KEY`, `X_AI_API_KEY`, `MONGODB_URI`, `CLOUDINARY_*`, `LINKEDIN_*`, `FACEBOOK_*` / `FB_PAGE_ID*`, `IG_ID*`, `TWITTER_*`, `PINTEREST_*`, `NEWS_API_KEY`, `PRIVATE_APP_ACCESS` (HubSpot). Each social platform needs its own developer app and access tokens.

---
Built by [Dennis Hickox](https://linkedin.com/in/dennis-hickox-1b0a10227) · Cyrus Group Innovations · MIT License
