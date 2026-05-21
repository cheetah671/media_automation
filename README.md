# Media Automation

This repository contains a small content automation stack for scraping, storing, reviewing, and publishing media items to a website and social platforms.

At a high level, the system is built around a single MongoDB collection that acts as the shared source of truth. The crawler fills that collection with fresh content, the website server lets you review and schedule it, and the Facebook and Instagram services publish the items once they are approved.

The project is organized around four main responsibilities:

- scrape new items from the source website
- store content metadata in MongoDB
- expose a Flask API for review and scheduling
- publish approved content to Facebook and Instagram

## System Overview

The project is not a single monolithic app. It is a set of small services that cooperate through MongoDB and HTTP endpoints:

- `webcrawling.py` discovers new products, craft stories, and blogs from the source site.
- `database.py` loads previously scraped content from local text files into MongoDB.
- `app.py` exposes review, approval, editing, and scheduling routes.
- `Facebook_app.py` and `instagram.js` pull the next approved item from the backend and publish it to the target platform.

That design keeps content ingestion, editorial review, and publishing separate, which makes it easier to run individual parts independently.

## Project Structure

```text
media_automation/
├── Database(MongoDB)/
│   └── database.py
├── Facebook/
│   └── Facebook_app.py
├── Instagram/
│   ├── instagram.js
│   ├── package.json
│   └── package-lock.json
├── Webcrawler(To add New items)/
│   └── webcrawling.py
└── Website/
	└── Website(Server)/
		└── app.py
```

## What Each Part Does

### Website server

The Flask app in [Website/Website(Server)/app.py](Website/Website%28Server%29/app.py) is the main coordination layer.

It connects to MongoDB and exposes routes that:

- validate access with a password check
- approve or reject items
- edit captions, dates, and posting times
- return documents ready for review
- return the next item ready to post
- update MongoDB when a post has been handled

This service is the central API used by the posting bots.

The routes are designed around editorial workflow rather than a generic CRUD API. For example, some endpoints mark items as rejected or update scheduling metadata, while others return only the subset of documents that are ready for review or ready for posting.

### Facebook publisher

The Flask app in [Facebook/Facebook_app.py](Facebook/Facebook_app.py) fetches the next postable item from the website API and publishes it to Facebook.

It:

- reads `FACEBOOK_ACCESS_TOKEN` from the environment
- fetches the next item from the remote `/post` endpoint
- downloads the source image
- resizes the image with Pillow
- overlays the project logo
- posts the final image and caption using `facebook-sdk`

In practice, the Facebook service is a render-and-publish step. It does not decide what should be posted; it only consumes the item selected by the central backend and turns it into a final image before publishing.

### Instagram publisher

The Node app in [Instagram/instagram.js](Instagram/instagram.js) performs the Instagram workflow.

It:

- uses `dotenv` for `IG_USERNAME` and `IG_PASSWORD`
- calls the website API to fetch the next item to publish
- uses `jimp` to resize and composite the image
- posts a feed photo, a story, or both depending on the status returned by the backend

The backend returns a `platform` value that controls the Instagram behavior. In the current code, that value determines whether the item is posted to the feed, sent as a story, or both.

Note: [Instagram/package.json](Instagram/package.json) currently points `start` to `node index.js`, but the repository contains `instagram.js`. Run the file directly unless you add an `index.js` entry point.

### Web crawler

The scraper in [Webcrawler(To add New items)/webcrawling.py](Webcrawler%28To%20add%20New%20items%29/webcrawling.py) pulls fresh content from the source site and inserts it into MongoDB.

It currently:

- scrapes products, craft stories, and blogs from clubartizen.com
- extracts names, links, descriptions, images, and image dimensions
- generates captions with Cohere
- inserts new records into MongoDB under the `Initial_database.items` collection

The crawler is responsible for content discovery and normalization. It gathers the source URL, preview image, dimensions, and extracted text, then converts that raw material into the item shape expected by the rest of the system.

### MongoDB loader

The script in [Database(MongoDB)/database.py](Database%28MongoDB%29/database.py) loads item data from local text files into MongoDB.

It reads saved names, links, images, descriptions, captions, and dimensions for:

- products
- crafts
- blogs

Then it inserts each item into the same `Initial_database.items` collection.

This loader is useful when you already have scraped data saved on disk and want to repopulate the database without scraping the source site again.

## Data Model

The MongoDB collection stores content items with fields similar to:

- `name`
- `image-url`
- `url-link`
- `description`
- `caption`
- `img-width`
- `img-height`
- `date_to_post`
- `time`
- `type`
- `approved`
- `recommended`
- `platform`
- `scrape_date_hash`

The backend uses numeric status values to decide when an item can be reviewed or posted.

Common status meanings in the current code are:

- `approved = 0` means the item has not yet been approved.
- `approved = 1..6` means the item is approved for one or more platform workflows.
- `recommended = 0` means the item is still in the normal queue.
- `recommended = 1` means the item has been selected for processing.
- `recommended = 2` is used for some scheduled or story-related cases.

These values are used by the API to filter the next item to show, edit, or post.

## Runtime Flow

1. The crawler or MongoDB loader inserts content into `Initial_database.items`.
2. The website server exposes review and scheduling endpoints.
3. Approvals and edits are written back to MongoDB.
4. The posting services fetch the next eligible item from the website API.
5. Facebook or Instagram publishes the content and marks it as handled.

More specifically, the manual review loop works like this:

1. A new item enters the database with `approved = 0`.
2. An editor reviews the item through the website workflow.
3. The item is assigned a posting date and time.
4. The posting service queries the backend at the scheduled time.
5. The backend returns the first eligible record, and the platform-specific service posts it.

## Prerequisites

- Python 3.10+ for the Flask and scraper scripts
- Node.js 18+ for the Instagram service
- A MongoDB Atlas cluster or another reachable MongoDB instance
- Facebook and Instagram credentials where applicable
- A Cohere API key if you want to regenerate captions in the crawler

## Environment Variables

The code currently contains some hard-coded secrets and connection strings. Before using it in production, move credentials into environment variables.

Recommended variables:

```bash
MONGODB_URI=
APP_PASSWORD=
FACEBOOK_ACCESS_TOKEN=
IG_USERNAME=
IG_PASSWORD=
COHERE_API_KEY=
```

## Setup

### Python dependencies

Create a virtual environment and install the Python packages used by the Flask and scraper scripts.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install flask flask-cors pymongo requests beautifulsoup4 python-dotenv pillow facebook-sdk cohere
```

### Node dependencies

Install the Instagram service dependencies from the Instagram folder.

```bash
cd Instagram
npm install
```

## Running The Services

### Website server

```bash
cd "Website/Website(Server)"
python3 app.py
```

The server exposes routes such as:

- `GET /`
- `GET or POST /jtop`
- `GET or POST /rej`
- `GET or POST /edit`
- `GET /view-doc`
- `GET /get-image-url`
- `GET or POST /send-edited-response`
- `GET /post`
- `GET or POST /send-approval`

### Facebook publisher

```bash
cd Facebook
python3 Facebook_app.py
```

You can then call `GET /post_to_facebook` to trigger a publish attempt.

### Instagram publisher

```bash
cd Instagram
node instagram.js
```

The app listens on `PORT` if set, otherwise it defaults to `4000`.

### Web crawler

```bash
cd "Webcrawler(To add New items)"
python3 webcrawling.py
```

This runs the scraper and then inserts new items into MongoDB.

### MongoDB loader

```bash
cd "Database(MongoDB)"
python3 database.py
```

This loads locally stored scraped data from text files into MongoDB.

## Notes

- The posting logic depends on the numeric approval and platform fields in MongoDB.
- The backend is tied to the `Initial_database.items` collection.
- The code assumes remote assets such as the logo image and source site are reachable at runtime.
- No automated tests are included in this repository.
- Several secrets and URIs are still hard-coded in the codebase, so this project should be treated as a prototype until those are moved into environment variables.

## Recommended Next Step

If you want, the next useful cleanup would be to replace the hard-coded credentials with environment variables and add a small `.env.example` file.
