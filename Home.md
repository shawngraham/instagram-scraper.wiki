on my machine, renamed this folder to instascraper

### memo to self on setting this up:

- need a scrapy config file in the directory above this,like so:

```
├── instascraper
│   ├── __init__.py
│   ├── items.py
│   ├── pipelines.py
│   ├── settings.py
│   └── spiders
│       ├── __init__.py
│       └── hashtag.py
└── scrapy.cfg

```

and it should contain roughly this:

```
# Automatically created by: scrapy startproject
#
# For more information about the [deploy] section see:
# https://scrapyd.readthedocs.io/en/latest/deploy.html

[settings]
default = instascraper.settings

[deploy]
#url = http://localhost:6800/
project = tutorial

```

## running this

I initially thought `hashtag` in `scrapy crawl hashtag` meant, 'replace hashtag with the thing you're looking for'. D'oh. 

Overthinking much? Just `$scrapy crawl hashtag` and it'll ask you for the tag you want.

Also, for posterity:

```
mkdir scrapytest
virtualenv scrapytest
source scrapytest/bin/activate
```

installed scrapy into the virtualenv
