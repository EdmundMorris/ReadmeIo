---
title: Ad Builder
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
Ad Builder is a line-by-line ad creation tool which allows you to mass produce and optimise your pay-per-click adverts. Ad Builder takes a feed of your latest products from Catalogues, along with their features and pricing. It combines this feed with a set of product variables (which you set to suit you) to automatically produce optimised PPC ads.
[block:api-header]
{
  "title": "Setup a configuration"
}
[/block]
Click the plus icon in the sidebar. Select a catalogue or import created in the products screen and name the configuration, click save.
[block:api-header]
{
  "title": "Set up an Ad"
}
[/block]
On the screen you will see elements. These are variables which make up a product, for example name, size, rating or any other attribute. These attributes used in the ad builder make up the dynamic nature of the ad, allowing a user to create an ad for every product in a catalogue. In this section items in {Curly_Brackets} are elements.

To start creating an Ad insert a campaign name and a group name. These are both used for more effective organisation of the account, making it easier to monitor and control Ads. You can use elements to dynamically create both campaign and ad group.

[block:api-header]
{
  "title": "Filters"
}
[/block]
Filters allow you to choose what product item will be advertised per ad group. For example, if you filter by {Make} {Model} for a car, the ad builder will only advertise the cheapest Ford Fiesta, Ford Focus etc. If you filter by {Colour} {Make} {Model}, the builder would advertise the cheapest Blue Ford Fiesta, Red Ford Fiesta and so on.

[block:api-header]
{
  "title": "Optimise an Ad , Line by Line"
}
[/block]
The Ad Builder is designed to make best use of Ad space, whilst allowing a user to easily create many ads instantly. To do this we split the ad up into sections, for Google these are:

  * Headline - 25 characters
  * Description Line 1 - 35 characters
  * Description Line 2 - 35 characters
  * Display URL - 35 characters 
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/1500051-ad1-714627.PNG",
        "ad1-714627.PNG",
        347,
        196,
        "#cfd2d4"
      ],
      "caption": "Google Ad Format"
    }
  ]
}
[/block]
Firstly we concentrate on the headline. In the first headline box in ad builder put the best version of the copy you can write. For example this could be:

> New {Model} bikes in stock.

In this example we have only used one element which will bring in data from our products, so {Model}. We are using 20 characters which are not part of the element (includes spaces and punctuation) so we only have 5 available for the element. If we are selling  bikes called Tiger, Cheetah, and Jaguar only one of these ads will fit into the character limit. From here we can look at the RAG (Red, Amber, Green)figures:

  * Red - Google will reject this advert
  * Amber - Google will accept this advert but it does not make the best use of space
  * Green - makes a good use of space and will be accepted by Google.

In this bike example, 2 will appear as Red and 1 as Green.

Knowing this, you would probably want to create a version of the headline that the other 2 will fit into. With the Ad Builder, when a Green Ad is created, it will not carry down to the next line, so we will only be making the next line for the remaining 2 items.
You may create the next line as:

> New {Model} bikes.

With this line created, the two remaining items will fit into this config but will both be Amber. This may not be a perfectly optimised Ad but it will use the products.

It is not always necessary to create a perfect ad for each item in the catalogue but you should always aim to have the last line in each section containing 0 Red Ads, then when you export you can have an Ad for every product.

You can then repeat this process for description line 1, description line 2 and the display URL.
[block:api-header]
{
  "title": "Keywords"
}
[/block]
Keywords are essential for driving customers to your ad. These can either be constructed using elements or just typing keywords. These can also be generated using Seeds. 

You can add keywords into a template and set the bid price per template.

We also support:
  * Broad Match - by adding a + before the keyword
  * Phrase Match - by enclosing keywords in “quotation_marks”
  * Exact Match - by enclosing keywords in [square_brackets]
  * Negative Match - by adding a - before the keyword

[block:api-header]
{
  "title": "Other features"
}
[/block]
Final URL - this is the deep link to the landing page that the ad will be tied to
Location - you can add a location to target from Google API and a radius around that location
AB testing - you can split 1 line in the RAG builder to add in an alternative ad, this will create 2 copy outputs, with 1 line differing in each

[block:api-header]
{
  "title": "Exporting"
}
[/block]
When your ad is fully complete, you then export it. Export constructs the best possible ad by combining the optimum version of each line, as well as any extras like destination URL. This is then displayed in a CSV format to transfer to Google Adwords Editor to manage your Ads.
[block:api-header]
{
  "title": "Seeds"
}
[/block]
In addition to the product variables that you set, Ad Builder also allows you to generate a set of “Seed” keywords to integrate into your campaigns. Seed keywords are descriptive terms such as “cheap”, “luxury”, or “last minute” that the user may search on, but are not necessarily product features.

By having these sets of Seed keywords, Ad Builder can easily multiply the number of adverts which it automatically generates for you, giving you a more optimised pay-per-click campaign overall.

### Using a Seed

Creating a Seed - In the seeds dialogue, click add a new seed and assign a name to it. Within this screen you can add a list of copy and related keywords:

  * Copy - words that you will use in the Ad itself, these can be words like “Cheap” or “Bargain”. These words will appear in the copy itself, so your Ads may be “Cheap Ford Fiesta” and “Bargain Ford Fiesta”.
  * Keywords - these are words that will appear in the keyword section related to the version of the copy the words are related to. For example, for the “Cheap” copy word, you may have the keywords “Cheapest” and “Cheaper”, these would generate in the keywords output and be associated to the version of the ad using the copy word.

Using a Seed - In the Ad Builder itself, seeds appear as separate variables. When a seed is used in the copy, it is treated just like another variable. For example you may construct a line of copy such as {Price-Seed} {Model} bikes. In the example of  “Cheap” and “Bargain” being keywords, we would have 2 versions of the copy, outputted as “Cheap Tiger Bikes” & “”Bargain Tiger Bikes”.

Seeds can be used as keywords only if needed, these will not add more ads to the output but will increase the number of keywords used.