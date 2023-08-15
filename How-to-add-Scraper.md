1. Create a new scraper class at: `scrapers/web_scraper/websites_scrapers` with name of `<domain-name>_scraper.py` (for example: `bbc_scraper.py`)
2. Inheritance the base interface class `WebsiteScraperBase` at `scrapers/web_scraper/websites_scrapers/website_scraper_base.py`
3. Implement needed functions by writing the XPaths in `scrapers/web_scraper/websites_scrapers/utils/xpaths.py` and Constants at `scrapers/web_scraper/websites_scrapers/utils/consts.py`:
   1. `_extract_article_urls_from_home_page`
   2. `_get_article_title`
   3. `_get_article_content_text`
   4. `_get_article_publishing_time`
   5. `_get_article_image_urls`
   6. `_check_unwanted_article`
   7. `_close_popups_if_needed`
4. Add the class instance and domain name to the `DOMAINS_HOME_PAGE_URLS ` list at `ScraperConsts` in the Constants file.
