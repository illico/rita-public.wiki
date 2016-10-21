The RITA platform supports rich RSS feed import of job details.  The format can be used in one of two ways: with all data provided within the feed, and using the feed as an index for web scraping.  The former option is preferred for efficiency reasons.  Additionally, we transmit if-modified-since headers to allow for intelligent delivery of only data newer than the last time the platform checked, as RSS is a polling feed, as well as a "traceback URL" usable to trigger import runs remotely.

## Basic RSS Structure

_Really Simple Syndication_ or _Rich Site Summary_, [_RSS_](https://en.wikipedia.org/wiki/RSS) is an XML-based format for content distribution.  Typical use is for syndication of blog articles, iTunes Podcasts, or other regularly published information.  Using basic RSS feed structures allows us to gather basic information (job reference, title, basic description, and URL) before polling the provided URL for additional details.  If only providing a basic feed the job detail pages should be appropriately marked up (using CSS classes, HTML identifiers, or stable XPath references) for easier data portability.

RSS should be UTF-8 encoded (and declared as such on the first line), text blocks should be CDATA-wrapped only where beneficial (descriptions which contain HTML entities where wrapping will increase readability and reduce size, etc.) and the resulting file should be served using Gzip compression to further reduce bandwidth costs and increase performance of the synchronization process.

Basic RSS is structured like this:

```rss
<?xml version="1.0" encoding="utf-8"?>
<rss version="2.0" xmlns:job="https://rita.illicohodes.com/job-rss/1.0">
    <channel>
        <title>Jobs at Your Company Here [or Jobs for your Source]</title>
        <link>http://example.com</link>
        <description>Job Opportunities</description>
        <language>en-US</language>
        <pubDate>Mon, 19 Jan 2015 07:08:42 GMT</pubDate>
        <category>Careers</category>
        <generator>Your ATS Here</generator>
        <ttl>120</ttl>
        
        <item>...</item>
        ...
    </channel>
</rss>
```

The `xmlns:job` line describes the capability for XML documents to contain additional domain-specific tags.  The rest of the tags used here are basic RSS ones.  It is important for the `<language>` tag to be present, and `<ttl>`, if present, will be used to generate the next polling time X minutes in the future.

Per-job data can be as basic as:

```rss
<item>
    <guid>Job-Reference-27</guid>
    <pubDate>2014-11-20</pubDate>
    <title>Assistant Cook</title>
    <link><![CDATA[http://yourcompany.com/job/27]]></link>
    <description>Some description goes here.</description>
</item>
```

Note that CDATA usage is optional.  It is recommended for links containing multiple `&` symbols that would require excessive escaping.  Descriptions should be plain text.


## RITA-Specific RSS Fields

To save the time (and server stress) needed to poll each job returned by a feed for additional details, such details can be provided within the feed itself.  Each `<item>` benefits from the following additional tags:

### Company Information

If a feed contains jobs for multiple companies, the identifying the company is required:

* `<job:company>` — The name of the company.

If the company has a logo available, the following may be optionally supplied:

* `<job:logo>` — The URL to the logo to use for this organization.

### Job Offer Duration

* `<job:starts>` — The ISO format date segment (YYYY-MM-DD) or complete date/time (YYYY-MM-DDTHH:MM:SS.M) of the start of the job, in UTC.
* `<job:expires>` — As per `<job:starts>` covering the expiry date of the job.

### Job Metadata

* `<job:category>` — A free-form job categorization; if used, a mapping between your categorization and RITA's internal categorization will need to be provided.
* `<job:status>` — One of the following values: `seasonal`, `internship`, or a comma-separated combination of `permanent` or `temporary`, and `full time` or `part time`.  (I.e. `permanent, part time`)
* `<job:naics>` — The numeric NAICS code representative of this job.

### Job Location

* `<job:city>` (required)
* `<job:region>` (province or state; required)
* `<job:country>` (required)
* `<job:postal>` (postal or zip code)
* `<job:address>`


## Traceback / Trigger URL

If your feed is accepted an unguessable URL will be provided which your own application can ping (HTTP GET) to trigger an immediate sync.  Attempts to trigger a sync while a previous sync is still running will be ignored.