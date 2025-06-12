---
title: CSV Importer
excerpt: A CSV importer use to bulk add or update records.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/b433424-Data_-_CSV_Importer.jpg",
        "Data - CSV Importer.jpg",
        3840,
        2160,
        "#dbbdc3"
      ],
      "caption": ""
    }
  ]
}
[/block]
CSV Importer can be used to bulk upload or edit records. 

This function is designed for users who are confident with the process and we recommend testing with a small amount of data first.
[block:callout]
{
  "type": "warning",
  "body": "This operation is a bulk insert, if multiple changes exist for one record in the CSV this may cause unexpected behaviour.",
  "title": ""
}
[/block]

[block:callout]
{
  "type": "warning",
  "body": "If a format is expected (e.g. date) and the data is not in this format, the import will continue but ignore that field."
}
[/block]

[block:callout]
{
  "type": "warning",
  "body": "Max file size is 20mb for a CSV upload."
}
[/block]

[block:callout]
{
  "type": "warning",
  "body": "Users should avoid using IE11 for large file uploads."
}
[/block]

[block:callout]
{
  "type": "success",
  "body": "Import files should be in UTF-8, this will ensure the importer manages special characters correctly."
}
[/block]