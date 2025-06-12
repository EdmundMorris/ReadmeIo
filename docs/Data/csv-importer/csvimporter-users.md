---
title: Users Importer
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
[block:callout]
{
  "type": "warning",
  "body": "Please read CSV Importer parent page for important information"
}
[/block]
## Users
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "Unique",
    "1-0": "UserEmail",
    "2-0": "fullName",
    "3-0": "Primary",
    "4-0": "roles",
    "5-0": "settings",
    "6-0": "password",
    "0-1": "Text",
    "1-1": "Text",
    "2-1": "Text",
    "4-1": "Text",
    "5-1": "Text",
    "6-1": "Text",
    "3-1": "Boolean",
    "0-2": "A way of describing a user uniquely in your data.  This will be used during the data import stage only, and can be in any format, i.e. if you are importing from multiple sources:  sourcename1_1, sourcename2_1",
    "3-2": "True / False",
    "4-2": "role1 role2 role3",
    "5-2": "Used to set any further settings on the user (not roles):\nsomeValue:hi someOtherValue:ho"
  },
  "cols": 3,
  "rows": 7
}
[/block]
## Targets

[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "User Email",
    "0-1": "String",
    "1-0": "Month",
    "2-0": "Year",
    "3-0": "Revenue",
    "4-0": "Revenue Stretch",
    "5-0": "Profit",
    "6-0": "Profit Stretch",
    "1-1": "Number",
    "2-1": "Number",
    "3-1": "Decimal",
    "4-1": "Decimal",
    "5-1": "Decimal",
    "6-1": "Decimal",
    "0-2": "Email the user use to login to CRM",
    "1-2": "Numerical representation of the calendar months eg: 01/ 1 for January",
    "2-2": "Calendar year \neg: 2019",
    "3-2": "Expected  Revenue for the user per month\neg: 20.5",
    "4-2": "Revenue stretch for the user per month\neg: 30.5",
    "5-2": "Expected Profit for the user per month\neg: 40.10",
    "6-2": "Expected Profit Stretch for the user per month\neg: 50.10"
  },
  "cols": 3,
  "rows": 7
}
[/block]