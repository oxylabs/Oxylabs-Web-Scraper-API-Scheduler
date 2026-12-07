# Oxylabs Web Scraper API Scheduler

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=oxylabs-web-scraper-api-scheduler&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-web-scraper-api-scheduler&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=oxylabs-web-scraper-api-scheduler&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-web-scraper-api-scheduler&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

> **Before you start:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. This tool is kept for customers who already use it. If you are new to Oxylabs, start with [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=Oxylabs-Web-Scraper-API-Scheduler&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=Oxylabs-Web-Scraper-API-Scheduler&groupid=877) instead.

- [What does the Scheduler do?](#what-does-the-scheduler-do)
- [Requirements](#requirements)
- [Setting up Python Environment](#setting-up-python-environment)
- [Installing Requirements](#installing-requirements)
- [Setting up Scraper API](#setting-up-scraper-api)
- [Stopping scheduler](#stopping-scheduler)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What does the Scheduler do?

This is a command-line tool for running [Web Scraper API](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=Oxylabs-Web-Scraper-API-Scheduler&groupid=877) jobs on a repeating schedule.
You give it a list of URLs and a payload describing the request; it registers the jobs, collects the
results, and writes them where you tell it to — a local directory, or cloud storage such as AWS S3,
Google Cloud Storage or Alibaba Cloud OSS.

Scheduling is optional. Run it once to process a batch of URLs, or set a daily, weekly or monthly
cadence with an end date, and stop it early by schedule id when you no longer need it.

No code is required: a setup wizard asks where results should go and how often to run, and the
payload itself can be generated in the Web Scraper API Playground.

## Requirements

* Python 3.9+

## Setting up Python Environment

1. Open a terminal or command prompt;
2. Clone this repository:
   ```
   git clone https://github.com/oxylabs/Oxylabs-Web-Scraper-API-Scheduler.git
   ```
3. Navigate to your project directory:
   ```
   cd Oxylabs-Web-Scraper-API-Scheduler/
   ```
4. Create a virtual environment using Python 3.9:
   ```
   python3.9 -m venv venv
   ```
5. Activate the virtual environment:
   - On Mac/Linux:
     ```
     source venv/bin/activate
     ```
   - On Windows:
     ```
     venv\Scripts\activate
     ```

## Installing Requirements

1. Ensure your virtual environment is activated
2. Install the required packages:
   ```
   pip install -r requirements.txt
   ```

## Setting up Scraper API

The only thing you need to set it up is to prepare a list of URLs and payload of the API parameters which can be generated in our Web Scraper API Playground. Below you will find general steps to run our Scraper API and a few examples of different options you have to run it.

Steps:
1. Generate payload by describing your scraping needs in Web Scraper API Playground (https://dashboard.oxylabs.io/?route=/api-playground&utm_source=github&utm_medium=referral&utm_content=oxylabs-web-scraper-api-scheduler&groupid=877).
2. Copy payload and store it either in `runtime_files/payload.json` or as a new file on your device.
![img_4.png](images/img_4.png)
3. Store URLs you wish to scrape in `runtime_files/urls.txt` or as a new file on your device. Each url must be separated by newline.
4. Run script which registers/performs your scraping jobs (ensure you have completed installation steps stated above and have environment activated).
    ```
    python3.9 run.py
    ```
5. This will start a setup wizard, where you have to provide information about your account and some other.
6. Enter your Oxylabs username and password. It will be cached into file `.env`. If you later wish to change it, just remove this file.

### Examples
#### Store completed jobs locally

1. Initiate `run.py` script.
   ```
   python3.9 run.py
   ```
2. When asked `Select where you wish to store the results.` enter `1` to choose `Locally`.
3. When asked `Full path to existing directory where results should be stored:` enter path to directory where completed jobs should be stored. This directory must already exist on your device.
4. That's it, completed jobs will be stored in desired location after some time, depending on the number of URLs you asked to scrape.

*Image of wizard for reference*

![img.png](images/img.png)

#### Store completed jobs in cloud

We support AWS S3, Google Cloud Storage, Alibaba Cloud OSS, and other S3-compatible destinations.
1. Initiate `run.py` script.
   ```
   python3.9 run.py
   ```
2. When asked `Select where you wish to store the results.` enter `2` to choose `Cloud`.
3. When asked `Path to cloud bucket and directory/partition where results should be stored:` enter path to your cloud directory where completed jobs should be stored. Bucket permissions should be adjust by using these instructions - https://developers.oxylabs.io/products/web-scraper-api/features/result-processing-and-storage/cloud-storage?utm_source=github&utm_medium=referral&utm_content=oxylabs-web-scraper-api-scheduler&groupid=877.
4. When asked `Do you want to schedule urls to be scraped repetitively?(y/n)` enter `n` as now we just want to scrape all URLs once.

*Image of wizard for reference*

![img_1.png](images/img_1.png)

#### Store completed jobs in cloud and schedule it to be repeated.
1. Initiate `run.py` script.
   ```
   python3.9 run.py
   ```
2. When asked `Select where you wish to store the results.` enter `2` to choose `Cloud`.
3. When asked `Path to cloud bucket and directory/partition where results should be stored:` enter path to your cloud directory where completed jobs should be stored. Bucket permissions should be adjust by using these instructions - https://developers.oxylabs.io/products/web-scraper-api/features/result-processing-and-storage/cloud-storage?utm_source=github&utm_medium=referral&utm_content=oxylabs-web-scraper-api-scheduler&groupid=877.
4. When asked `Do you want to schedule urls to be scraped repetitively?(y/n)` enter `y`.
5. Next you have to select frequency. 
   * If you choose `Daily`, you will need to enter hour scraping jobs will run each day.
   * If you choose `Weekly`, you will need to select weekday scraping jobs will run each week.
   * If you choose `Monthly`, you will need to enter day scraping jobs will run each month.
6. Lastly, you will be asked to specify date and time when scheduler should stop. You MUST enter end time in format of `2032-12-21 12:34:45`. You will be able to stop scheduler before end time. Example of how to do it is in next section.
7. You will get schedule id, which you should save.

*Image of wizard for reference*

![img_2.png](images/img_2.png)

#### Optimize cloud storage.
When saving your scraping results in cloud storage, you can also define dynamic file and folder names. This allows you to include `{source}`, `{query}`, `{job_id}`, and `{extension}` directly in your specified cloud path (e.g., `s3://your.bucket/{{ source }}_{{ query }}.json`). For more information on how to utilize this feature, check out [File name templating](https://developers.oxylabs.io/products/web-scraper-api/features/result-processing-and-storage?utm_source=github&utm_medium=referral&utm_content=oxylabs-web-scraper-api-scheduler&groupid=877) documentation.

## Stopping scheduler
1. Initiate `run.py` script.
   ```
   python3.9 stop.py
   ```
2. Enter your username and password.
3. Select schedule id you wish to deactivate.

*Image of wizard for reference*

![img_5.png](images/img_5.png)

## Practical use cases

| Use case | How the Scheduler fits |
| --- | --- |
| Daily price or availability checks | Schedule the same URL list and compare each run's output |
| Ranking and visibility tracking | Weekly or monthly runs of a fixed set of search queries |
| Keeping a dataset current | Results land straight in S3, Google Cloud Storage or another S3-compatible bucket |
| One-off bulk collection | Answer `n` to the scheduling question and the batch runs once |
| Organizing output automatically | File name templating puts `{{source}}`, `{{query}}` and `{{job_id}}` in the path |
| Running without writing code | The wizard handles credentials, destination and cadence |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Results where you already work:** local disk or S3-compatible cloud storage, with templated file names.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/scraper-api/web/pricing?utm_source=github&utm_medium=referral&utm_content=Oxylabs-Web-Scraper-API-Scheduler&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What do I need to run it?

Python 3.9 or newer, an Oxylabs Web Scraper API username and password, a list of URLs, and a payload.
The payload can be generated in the Web Scraper API Playground and saved to
`runtime_files/payload.json`.

### Where can results be stored?

Locally in a directory that already exists, or in cloud storage — AWS S3, Google Cloud Storage,
Alibaba Cloud OSS and other S3-compatible destinations. Bucket permissions are covered in the
[cloud storage documentation](https://developers.oxylabs.io/products/web-scraper-api/features/result-processing-and-storage/cloud-storage?utm_source=github&utm_medium=referral&utm_content=Oxylabs-Web-Scraper-API-Scheduler&groupid=877).

### How do I stop a schedule?

Run `stop.py`, enter your credentials, and pick the schedule id you want to deactivate. Save the
schedule id the wizard prints when you create a schedule — you need it later.

### What cadences are available?

Daily, weekly or monthly, each with an end date you set when creating the schedule. The end time must
be given as `2032-12-21 12:34:45`.

### Can I control the file names in cloud storage?

Yes. File name templating lets you place `{{source}}`, `{{query}}`, `{{job_id}}` and `{{extension}}`
directly in the cloud path — see
[result processing and storage](https://developers.oxylabs.io/products/web-scraper-api/features/result-processing-and-storage?utm_source=github&utm_medium=referral&utm_content=Oxylabs-Web-Scraper-API-Scheduler&groupid=877).

## Learn more

- [Web Scraper API documentation](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=Oxylabs-Web-Scraper-API-Scheduler&groupid=877)
- [Result processing and storage](https://developers.oxylabs.io/products/web-scraper-api/features/result-processing-and-storage?utm_source=github&utm_medium=referral&utm_content=Oxylabs-Web-Scraper-API-Scheduler&groupid=877)
- [Web Scraper API pricing](https://oxylabs.io/products/scraper-api/web/pricing?utm_source=github&utm_medium=referral&utm_content=Oxylabs-Web-Scraper-API-Scheduler&groupid=877)

Related repositories: [Python SDK](https://github.com/oxylabs/oxylabs-sdk-python), [Go SDK](https://github.com/oxylabs/oxylabs-sdk-go), [Quick Start Guide](https://github.com/oxylabs/quick-start-guide)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=Oxylabs-Web-Scraper-API-Scheduler&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
