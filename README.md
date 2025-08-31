# -XML-Sitemap-Generator

A Python script that automatically generates an XML sitemap for your website by scanning HTML files in a directory and its subdirectories.

## Features

- Recursively scans directories for HTML files
- Generates standard XML sitemap format
- Handles index.html files properly (removes them from URLs)
- Converts Windows backslashes to forward slashes for web URLs
- Configurable change frequency and priority settings

## Usage

1. Set the `base_url` variable to your website domain
2. Set the `folder_path` variable to your HTML files directory
3. Optionally adjust `changefreq` and `priority` values
4. Run the script: `python XML.py`

## Requirements

- Python 3.x
- Standard library modules: `os`, `xml.etree.ElementTree`, `xml.dom.minidom`

## Configuration

```python
base_url = "https://yourwebsite.com"  # Your website URL
folder_path = r"C:\path\to\your\html\files"  # Path to HTML files
changefreq = "weekly"  # Change frequency: always, hourly, daily, weekly, monthly, yearly, never
priority = "0.8"  # Priority: 0.0 to 1.0
```

## Output

The script generates a `sitemap.xml` file in the current directory with the following structure:

```xml
<?xml version="1.0" ?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://yourwebsite.com/page1.html</loc>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>
  <!-- more URLs -->
</urlset>
```

## Notes

- The script removes `index.html` from URLs as it typically represents the root of a directory
- All backslashes are converted to forward slashes for proper web URLs
- The generated sitemap follows the standard sitemap protocol' > Programme/README_XML.md
