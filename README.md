# Document.Downloader

First version of my court-document download workflow: Selenium logs in, searches each case ID, opens its files and clicks "Download ZIP", one case at a time, then renames the zip after the case.

It worked, but every step went through the browser, so it was slow and broke whenever the page layout shifted. [legal.download](https://github.com/fepaziani/legal.download) replaced it: the browser is used only to log in, and the downloads go through the portal's own endpoints in parallel.

Kept here to show where that design came from. The URL, element IDs and credentials in `document_downloader.py` are placeholders.
