# xml-sitemap-validation-lab
Python XML sitemap validation examples, HTTP response experiments and troubleshooting resources for Google Search Console sitemap errors.
https://www.seoglint.com/blog/sitemap-could-not-be-read.html
# XML Sitemap Validation Lab

A Python-based educational project investigating
XML sitemap parsing and HTTP response behavior.

Developed as a companion to SEOGlint's sitemap
troubleshooting research.

## Research Overview

The original investigation includes 12 controlled
sitemap test cases.

Four cases deliver identical XML content using
different HTTP responses.

| HTTP Status | XML Parsed |
|-------------|------------|
| 200 | Yes |
| 403 | Yes |
| 404 | Yes |
| 503 | Yes |

## What This Demonstrates

- HTTP accessibility and XML parsing are separate checks.
- An XML document can remain parseable inside an error response.
- HTTP 200 can still contain unexpected content.
- Invalid XML escaping can break sitemap processing.

## Included Files

- experiment.py
- sitemap.xml
- README.md

## Requirements

Python 3.9 or later.

No external dependencies are required.

## Run the Experiment

```bash
python experiment.py
```

The script starts a temporary local HTTP server,
serves the same XML content with four HTTP statuses,
parses each response and prints the results.

## Expected Results

| HTTP | Parsed | HTTP Success |
|------|--------|--------------|
| 200 | True | True |
| 403 | True | False |
| 404 | True | False |
| 503 | True | False |

## Limitations

This educational reproduction covers four scenarios
from the wider 12-case investigation.

It does not reproduce Google's internal crawling
or indexing systems.

## Complete Research

[Sitemap Could Not Be Read — 12 Controlled Tests](https://www.seoglint.com/blog/sitemap-could-not-be-read.html)

## Author

Muhammad Ilyas

Founder of [SEOGlint](https://www.seoglint.com/)from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path
from threading import Thread
from urllib.request import urlopen
from urllib.error import HTTPError
import xml.etree.ElementTree as ET


XML = Path(__file__).with_name("sitemap.xml").read_bytes()

STATUSES = [200, 403, 404, 503]


class SitemapHandler(BaseHTTPRequestHandler):

    def do_GET(self):
        path = self.path.strip("/")

        if path not in {str(s) for s in STATUSES}:
            self.send_error(404)
            return

        self.send_response(int(path))
        self.send_header("Content-Type", "application/xml")
        self.send_header("Content-Length", str(len(XML)))
        self.end_headers()
        self.wfile.write(XML)

    def log_message(self, *args):
        pass


def run_experiment():
    server = HTTPServer(("127.0.0.1", 0), SitemapHandler)
    port = server.server_port

    thread = Thread(
        target=server.serve_forever,
        daemon=True
    )
    thread.start()

    try:
        for status in STATUSES:
            url = f"http://127.0.0.1:{port}/{status}"

            try:
                response = urlopen(url, timeout=5)
            except HTTPError as error:
                response = error

            with response:
                body = response.read()
                code = response.code

            try:
                ET.fromstring(body)
                parsed = True
            except ET.ParseError:
                parsed = False

            print(
                f"HTTP {code} | "
                f"XML parsed: {parsed} | "
                f"HTTP success: {200 <= code < 300}"
            )

    finally:
        server.shutdown()
        server.server_close()
        thread.join()


if __name__ == "__main__":
    run_experiment()
