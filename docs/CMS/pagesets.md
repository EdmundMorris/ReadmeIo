---
title: Pagesets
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
Pagesets provides mass production of landing pages for pay-per-click adverts, so that you have a unique and highly optimised landing page for each product and its variables for every advert campaign. Pagesets uses the data from Catalogues so that your landing pages are always up-to-date and, if you are using Monetise, in line with the adverts produced by Ad Builder. 
[block:api-header]
{
  "title": "Set Up a One Tier Pageset"
}
[/block]
In the pageset config screen you can set up a pageset to generate. Click ‘New pageset’ and choose the following:
  * Name - the name of the pageset 
  * Catalogue - the products used to generate the landing pages
  * Site - the site the pages will publish to
  * Root page template - the template of the parent of the pageset. This is the parent page of the pageset. It is usually a static page with links taking the user to the pageset pages 
  * PLP template - template used for the product landing page
  * PLP catalogue - the product catalogue used to generate the lowest level of a pageset

Once this is complete you can move directly to generation.

[block:callout]
{
  "type": "info",
  "body": "If required, the homepage can be used as the root but is usually not advised",
  "title": "Root Page"
}
[/block]

[block:api-header]
{
  "title": "Set Up a Multi-Tier Pageset"
}
[/block]
A multi-tier pageset allows you to generate a set of pages using multiple catalogues, where there is a link between the catalogues. We call levels of the hierarchy which are not the lowest level CLPs (category landing pages). For example in the travel industry could be:
Destinations (with a list of countries) ⇾ Countries (with a list of resorts) ⇾ Resorts (with a list of hotels) ⇾ Hotels.

To do this:
  * Click on the level of the hierarchy which this new CLP “level” will live above. So in the above example to create “Resorts”, click “Hotels”.
  * Click Add button to create a new level above the current level.
  * Select the catalogue, template, and grouping. Grouping is the field, present in both parent and child products, which forms the link between them
  * Save

You can add as many levels as necessary to create the pageset.


[block:api-header]
{
  "title": "Generate a Pageset"
}
[/block]
Clicking generate pageset will generate the landing pages to the chosen destination site.