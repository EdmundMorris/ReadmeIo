---
title: Offers Configs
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
Holistic’s Offer Config allow you to set up offers to display on your website from Travelink.  An Eysys developer will set up your Travelink within your Organisation settings allowing you to create offers on your website. 

To create a new config in Holistic select ‘CMS’ then select ‘Offer Config’. The Offers Config contains two tabs Offer Config Details and Offer Config Parameters. These two tabs will need to be completed to create the config. The ‘Progress’ section reflects what parts that have not be completed that must be completed. 
[block:api-header]
{
  "title": "Offers Config Details"
}
[/block]
The fields present on this tab are outlined below, as each section is completed ‘Done’ will appear in the ‘Progress’ section. 

## Offers Config Name
  * This can be anything the user wishes to name their offer config 
  * Suggest using a name strategy such as Destination / Products / Offers 
  * Click on the field  and enter the name you wish to name your config 

## Initiation Date 
  * Date the offer will start running
  * Click on the field and a calendar will appear 
  * Use the first drop down to set the time for the offer to initiate 
  * Use the calendar drop downs or arrow to select the day for the offer to initiate from the start 

## Execution date 
  * Date the offer will finish running 
  * Click on the field and a calendar will appear 
  * Use the first drop down to set the time for the offer to execute on 
  * Use the calendar drop downs or arrow to select the day for the offer to execute on 

## Delay 
  * The delay is how often the configs is updated with Travelink 
  * This can be set using days or hours 
  * Click on the arrow icons in the field or type the number of the days or  hours you wish to apply 
  * Click on the days to reveal a drop down with the option to select days or hours

## Connector 
  * The Dynamic Package Toggle gives you the option to use dynamic package or accommodation only 
      * On - Pulls back Dynamic Package results 
      * Off - Pulls back accommodation only results 

## Site & Pages 
  * This section allows you associate a website and webpages to your offer config
  * Firstly choose the site, only one website can be associated with an offer config
  * Click on the sites field and a dropdown of site will appear 
  * Click on the site you wish to associate with the offers config 
  * Secondly, choose the page you want the offer config to appear on. Multiple web pages can be associated with an offer config 
  * Click on the page field to reveal a drop down of all web pages on the site selected 
  * All page titles reflect their absolute pathways 
  * Click on the page you wish associate the offer config with 
  * To associate the offer config with more than one web page click the plus icon to add more page fields
[block:api-header]
{
  "title": "Offer Config Parameters"
}
[/block]
Below the fields present on this tab are outlined, as above when each section is completed ‘Done’ will appear in the ‘Progress’ section to indicate all fields on this tab that need to be filled in are. 

## Product code 
  * The product code reflects the Travelink Product code 
  * Click on the field and enter the product code of the product you wish to use for the offer config

## Location 
  * You can add a location to a config to pull through offers specifically for the location entered 
  * Location can be added to the config in the following way - Resort / Region / Country 
  * Only one of the above needs to be filled in 
  * Click on the relevant field and enter the location 
  * Multiple locations can be added by clicking the plus icon 

## Best Occupancy 
  * If desired best occupancy can be added to the offer config  
  * Using the toggle you can turn best occupancy on or off 
  * When best occupancy is turn on for an offer config you can select how many adults and children 
  * Click on the Adults field and use the arrow icon or type in the amount of adults for best occupancy 
  * Click on the ‘N. Children’ field and use the arrow icon or type the amount of children for best occupancy 

## Duration 
  * The reflect the length of the offer 
  * Eg, 7 days
  * Click on the duration field and use the arrow icons to adjust number of days
  * Alternatively you can type in the number of days 

## Dates 
  * Dates applies to the start date the offer applies to, the departure date  
  * Click the field and calendar appears 
  * Click on the date of the 1st day the offer will apply to 
  * If this offer applies to more than one time period click on the plus icon to add more dates in  

## Flexibility
  * Flexibility refers to the number of days flexibility either the departure date selected for the offer  
  * Airports 

## Airports
  * Destination Airport 
      * Here the desired departure airport can be entered 
      * Only one departure airport can be entered 
      * Click on the departure airport field and enter the Airport code of the departure airport in capitals 
  * Destination Airports 
      * Here the destination airports for the offer can be added
      * Enter the Destination airport codes into the field in capitals 
      * Multiple Destination airports can be entered by selecting the plus icon

## Progress Validation 
  * The Progress section to the right of the config will display is there are any uncompleted parts of the config
  * To begin the Progress section will display as below
      * Offer Config Details - NOT DONE
          * The config has no name
          * Initial execution time must be before last execution time
          * The config needs to belong to a website
      * Offer Config Parameters - NOT DONE
          * The product field is empty
          * Locations need to be filled in. Please fill in at least one field per location
          * There are invalid date(s)
          * Please select a departure airport
          * The destination airports are invalid
  * When each tab is completed and all the information required for the offer config has been entered the Progress section will look as below 
      * Offer Config Details - DONE
      * Offer Config Parameters - DONE
  * Once completed the offer config can be saved by clicking ‘Save Config’ 
  * If the initiation date was set to start immediately then results will appear in holistic,  these results will display on associated web pages on the website. 
[block:api-header]
{
  "title": "Embedded Accommodation"
}
[/block]
To display embedded accomodation on your website you will need to firstly set up your offers config and then fill in 5 nodes on the web page's template you wish to display the embedded accommodation.  These nodes are titled Accommodation Ids, Accommodation Label, Accommodation Type, Product and Title. It is important to that if the Product node is not filled in, the embedded accommodation will not display on the website.

The nodes displayed below are located on the template

## Accommodation Ids
  * This node requires a list of accommodation ids from Travelink (which can be found in the catalogues).
  * This will narrow the embedded accomodation results down to the specific accommodation you have chosen.
  * The ids need to be comma separated, eg: HOT0000862,HOT0000521,HOT0000857.

## Accommodation Label
  * Here you need to input just one label. 
  * The label value needs to match the value of the Label column in the accommodation catalogues. Eg: Economy or Premium.

## Accommodation Types
  * This node can also have multiple values. 
  * To do this, add the accommodation types, and separate them by commas, eg, Chalet,Hotel,Apartment.

## Product
  * This is the most important node. If it is not filled in then the embedded accommodation results will not display.
  * You need to add a product code for the set of results you require, this will be the product code in Travelink. 

## Title
  * This is a generic node, where you can add text to display as the title above the embedded accommodation.