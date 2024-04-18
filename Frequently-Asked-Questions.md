## How does Zimit work?

At its heart, Zimit is a web scraper (or web spider). It starts a real browser and explores a website mostly like a user would.

The only difference is that this is done in a more systematic manner, with what is called a _crawler_ (for the curious minds, the crawler used by Zimit is developed by the [Webrecorder](https://github.com/webrecorder) team and named [Browsertrix Crawler](https://github.com/webrecorder/browsertrix-crawler)).

The crawler is based on a processing queue of URLs that are to be crawled. It starts with one URL (page) in the queue, named the **seed page**, and normally stops when the processing queue is empty.

For every page, the crawler will:
- load the page in its browser;
- capture all resources fetched when loading the page, _i.e._
  - HTML, CSS and JS code, but also all assets like images and fonts;
  - these resources are then saved in a set of WARC files, which is a standard archive for web content (see https://iipc.github.io/warc-specifications/specifications/warc-format/warc-1.1/)
  - search for links to other pages;
  - add every link that is both **new** (i.e. not already processed) and matching user exploration criteria to the processing queue.

The process repeats over and over until all pages have been explored and all content has been saved to WARC files.

Once the crawler completes its run, Zimit starts a conversion from its collection of WARC files to a single ZIM archive. This is done with a tool developed by openZIM named warc2zim. If you ignore all the subtleties this step really is a file format conversion.

## What is important to configure in Zimit?

Two things are essential for proper Zimit operation:
1. the seed URL, i.e. where you want to start the website exploration
  - this is obviously mandatory, otherwise Zimit won't know what you want to archive;
  - this will be the homepage of your ZIM;
2. the exploration criteria
  - while important, a default value is proposed, so it is not mandatory but you will frequently have to customize it.

## How do I specify the exploration criteria?

The exploration criteria is very important since it tells the scraper which pages must be explored, and where to stop.

There are mostly three solutions to configure the exploration criteria:
1. the `--include` and `--exclude` regular expressions;
2. the `--scopeType` value;
3. rely on default settings.

All details are explained in the [Browsertrix Crawler documentation](https://crawler.docs.browsertrix.com/user-guide/crawl-scope/)

### The `--include` and `--exclude` regular expressions

These regular expressions are what the crawler really uses to decide which pages must be explored. 

While very powerful and very close to the program, they also need quite a lot of technical abilities to be configured. 

Should you need to learn a bit (or a lot) about regular expressions, you can for instance have a look at https://www.freecodecamp.org/news/practical-regex-guide-with-real-life-examples/.

The crawler is capable to use a list of regular expression, but for now Zimit supports only one value for include and one value for exclude.

Every time the crawler finds a new page URL (not assets, see below for details) to explore, it checks:
- is the URL matching at least one `include` regular expression?
  - if no, the page is not considered for later exploration
  - if yes, is the URL matching at least one `exclude` regular expression?
    - if no, the page is added to the processing queue
    - if yes, the page is not considered for later exploration

### The `--scopeType`

The scope is a simplification to avoid writing regular expression for situation regularly encountered. It is in fact transformed into an `--include` regular expression by the crawler.

### The default

If you do not specify any `--scope`, `--include` and `--exclude` regular expressions, then Zimit default is to use a `prefix` scope.

### Is it possible to use a `--scope` and `--include` / `--exclude`?

The scope is just a simplification to avoid user to have to write a regular expression. It is transformed into an `--include` regular expression. In the end, the crawler uses only `include` and `exclude` regular expression. Since the crawler supports an unlimited number of `--include` and `exclude` expression, it is possible to use both the `scope`, `include` and `exclude` parameters

## I have many assets hosted in external websites, must I adapt the exploration criteria?

You probably should not adapt the exploration criteria for images and other assets hosted on external websites / domain names. Recall that the exploration criteria only specify which links / pages have to be explored. Once a page is explored, every assets needed for its display are automatically loaded, no matter where they are located on the Internet.

The only exception is assets which are not displayed (and hence loaded) on the page, but only linked to. For instance links to PDF are usually not considered as a page resource and hence not loaded, you have to configure the crawler to explore them one by one.

For the technical minds, a basic rule (a bit simplified, but mostly correct) is that every assets located in a `src` attribute will be automatically fetched while assets located in a `href` attribute have to be explored and hence added to the exploration criteria.