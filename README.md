<p align="center">
  <img src="docs/images/icon.svg" width="128" height="128" alt="Project icon: music notes above a database on a teal tile">
</p>

<h1 align="center">Musixmatch ETL pipeline on AWS</h1>

<p align="center">
  <b>A serverless pipeline that turns the Musixmatch weekly chart into tables you can query with SQL.</b><br>
  Two Python Lambda functions, one S3 bucket, a Glue catalog and Athena.
</p>

<p align="center">
  <img alt="Python 3" src="https://img.shields.io/badge/Python-3-3776ab?style=flat-square&logo=python&logoColor=white">
  <img alt="AWS Lambda" src="https://img.shields.io/badge/AWS-Lambda-ed7100?style=flat-square">
  <img alt="Amazon S3" src="https://img.shields.io/badge/Amazon-S3-5c9414?style=flat-square">
  <img alt="AWS Glue and Amazon Athena" src="https://img.shields.io/badge/Glue-Athena-8c4fff?style=flat-square">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-transform-150458?style=flat-square&logo=pandas">
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#the-data">The data</a> ·
  <a href="#set-it-up">Set it up</a> ·
  <a href="#query-it">Query it</a> ·
  <a href="#known-limits">Known limits</a> ·
  <a href="#questions">Questions</a>
</p>

<p align="center">
  <img src="docs/images/architecture.svg" width="100%" alt="Architecture: a daily schedule starts the extractor Lambda, which saves Musixmatch data to S3 as JSON. An S3 trigger starts the transformer Lambda, which writes CSV. Glue catalogs the CSV and Athena queries it.">
</p>

## Highlights

<table>
  <tr><td nowrap>☁️ <b>Serverless</b></td><td>No machine to run or patch. Each step starts only when there is work to do.</td></tr>
  <tr><td nowrap>⏱️ <b>Automatic</b></td><td>A daily schedule starts the extract, and each new raw file starts the transform.</td></tr>
  <tr><td nowrap>🗂️ <b>Raw data kept</b></td><td>The original API response stays in S3, so the data can be transformed again later.</td></tr>
  <tr><td nowrap>🔎 <b>Plain SQL</b></td><td>Athena reads the CSV files directly from S3. There is no database to load.</td></tr>
</table>

## How it works

1. **Extract.** CloudWatch starts the first Lambda once a day. It requests the top 50 tracks of the
   weekly US chart, limited to tracks with lyrics, and saves the response as JSON.
2. **Transform.** The new file triggers the second Lambda. It picks seven fields per track, writes them as
   CSV with pandas and moves the raw file to `processed/`.
3. **Load and query.** A Glue crawler infers the schema and stores it in the Data Catalog. Athena then runs
   SQL on the files.

**Bucket layout**

```text
your-bucket/
├── raw_data/
│   ├── tobe_processed/     new API responses (JSON)
│   └── processed/          responses that are already transformed
└── transformed_data/
    └── album_data/         one CSV per run, read by Glue and Athena
```

## The data

Each row is one track from the chart. These rows come from the saved run in the notebook (February 2024):

| track_id | track_name | rating | artist_name | artist_id | music_genre |
| --- | --- | --- | --- | --- | --- |
| 115540123 | Tha Crossroads | 62 | Bone Thugs-n-Harmony | 13790959 | Rap |
| 123691679 | I Want It That Way | 90 | Backstreet Boys | 271 | Teen Pop |
| 227606494 | Dreams - 2004 Remaster | 91 | Fleetwood Mac | 158 | Soft Rock |
| 87289573 | Piano Man | 79 | Billy Joel | 85 | Folk-Rock |
| 275531025 | Older | 98 | Lizzy McAlpine | 35438536 | Pop |

The seventh column, `track_share_url`, links to the track on Musixmatch. `music_genre` is the first genre
listed for the track, or `N/A` if there is none.

## What is in this repository

| Path | What it is |
| --- | --- |
| [`scripts/musixmatch_api_data_extractor.py`](scripts/musixmatch_api_data_extractor.py) | Lambda 1: API to raw JSON in S3 |
| [`scripts/musixmatch_data_transformation_and_loader.py`](scripts/musixmatch_data_transformation_and_loader.py) | Lambda 2: raw JSON to CSV in S3 |
| [`notebooks/musixmatch_data_etl.ipynb`](notebooks/musixmatch_data_etl.ipynb) | The same extract and transform steps, to explore on your PC |
| [`Lambda Layer (external function .zip)/`](Lambda%20Layer%20%28external%20function%20.zip%29) | `requests` 2.28.2 packaged as a Lambda layer |

## Set it up

You need an AWS account and a [Musixmatch API key](https://developer.musixmatch.com/).

### Try it locally first

```bash
git clone https://github.com/supa019/musixmatch-etl-aws-pipeline.git
cd musixmatch-etl-aws-pipeline
pip install requests pandas notebook
jupyter notebook notebooks/musixmatch_data_etl.ipynb
```

Enter your key in the `musixmatch_api_key` cell and run the notebook. Remove the key before you commit.

### Deploy to AWS

1. **Bucket:** create an S3 bucket and set its name in **both** scripts. They contain different example names.
2. **Extractor:** create a Python Lambda from `musixmatch_api_data_extractor.py`.
   - Add the environment variable `musixmatch_api_key`.
   - Add a layer with `requests` (see the note below).
   - Allow `s3:PutObject` on the bucket.
3. **Transformer:** create a Python Lambda from `musixmatch_data_transformation_and_loader.py`.
   - Add a layer with pandas, such as the AWS managed layer **AWSSDKPandas**.
   - Allow `s3:ListBucket`, `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject`.
4. **Both functions:** point the handler setting at `lambda_handler` in the script, and raise the timeout from
   the default 3 seconds to about one minute.
5. **Schedule:** add a daily CloudWatch Events (now EventBridge) rule that starts the extractor.
6. **Trigger:** add an S3 trigger to the transformer for new objects with the prefix
   `raw_data/tobe_processed/` and the suffix `.json`.
7. **Catalog:** point a Glue crawler at `transformed_data/album_data/` and run it after the first CSV arrives.

> [!NOTE]
> The included layer contains `requests` but not the packages it depends on. If the function reports a missing
> module such as `urllib3`, `idna` or `certifi`, build a complete layer:
> run `pip install requests -t python`, then zip the `python` folder.

> [!IMPORTANT]
> Keep the `raw_data/tobe_processed/` prefix on the S3 trigger. Without it, the files that the function writes
> would start it again.

## Query it

The examples assume that the crawler named the table `album_data`, after the folder.

**Genres in the latest run**

```sql
SELECT music_genre, COUNT(*) AS tracks
FROM album_data
WHERE "$path" = (SELECT MAX("$path") FROM album_data)
GROUP BY music_genre
ORDER BY tracks DESC;
```

**Highest rated tracks**

```sql
SELECT track_name, artist_name, MAX(CAST(rating AS integer)) AS rating
FROM album_data
GROUP BY track_name, artist_name
ORDER BY rating DESC
LIMIT 10;
```

## Known limits

This is a learning project, and some things are kept simple.

- The chart is **weekly** but the schedule is daily, so the same track appears in many files.
- The CSV has no date column. The time of a run is only in its file name, which Athena shows as `"$path"`.
- If the API request fails, the extractor stops with an error and does not retry the request itself.
- AWS resources are created by hand. There is no Terraform, SAM or CloudFormation template.

## Questions

<details>
<summary><b>What does it cost to run?</b></summary>

The volume is small: one short run a day and 50 rows per file. Lambda, S3, Glue and Athena are still billed by
use, so check the current AWS prices and set a budget alert.
</details>

<details>
<summary><b>Can I use the chart of another country?</b></summary>

Yes. Change `country=us` in the request address in the extractor. `page_size` sets the number of tracks.
</details>

<details>
<summary><b>Values are in the wrong columns in Athena. Why?</b></summary>

A name that contains a comma is quoted in the CSV, and the default Glue table format does not read quotes. Set the
table's serde to `org.apache.hadoop.hive.serde2.OpenCSVSerde`.
</details>

<details>
<summary><b>Nothing arrives in the transformed folder. Where do I look?</b></summary>

Open the CloudWatch logs of the transformer. The usual causes are a missing pandas layer, a different bucket name in
the two scripts, or a trigger with the wrong prefix.
</details>

## Contributing

Found a problem or have an idea? Open an
[issue](https://github.com/supa019/musixmatch-etl-aws-pipeline/issues) or a pull request. Remove API keys from code,
logs and screenshots first.

<sub>This is an independent project. It is not affiliated with or endorsed by Musixmatch or Amazon Web Services.
Use of the data is subject to the [Musixmatch API terms](https://developer.musixmatch.com/).</sub>
