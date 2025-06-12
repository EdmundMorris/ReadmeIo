---
title: Recommenders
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
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/abdf446-Personalise_-_Recommenders.jpg",
        "Personalise - Recommenders.jpg",
        3840,
        2160,
        "#decdbe"
      ],
      "caption": ""
    }
  ]
}
[/block]
Recommenders is used for content matching and helps to manage the behaviour of the recommendations. We set you up with the api, and you can then manage the design for this, using important tags to build up themes with event tags you want to calculate on. The more the user interacts, the more we can build up a ‘theme’ and ‘stage’ for them, allowing the delivery of more relevant content.


[block:api-header]
{
  "title": "Adding a Recommender"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/5af7125-Personalise_-_Create_Recommender.jpg",
        "Personalise - Create Recommender.jpg",
        3840,
        2160,
        "#bbc3d8"
      ],
      "caption": ""
    }
  ]
}
[/block]
To create a recommender click the ‘New recommender’ button in the top right corner. A new display will show, called Create Recommender, where you need to fill in the following form fields.

Name - the name of your recommender which will be displayed within holistic.

### Recommender tab
  * Max days to go back - this limits the amount of events used by the recommender by day. This is done for performance or to make sure the recommender only uses “current” events.
  * Event limit -  this limits the amount of events used by the recommender by event total. This is done for performance or to make sure the recommender only uses “current” events.
  * Brand - click the dropdown list to select the brand you wish to apply the recommender to. This is useful for selecting when you have multiple brands linked to the holistic.
  * Content type - by selecting the radio button for content type, a drop down list will appear allowing you to select which content type you wish to display. You can then choose to use text content, or image content, depending on which type of personalised content you want to display.
  * Landing page key - by selecting the radio button for using landing page key, a drop down box becomes active where you can choose the page which the customer will get to when clicking on the content within the email. 
  * Event type - click to choose the event types which will be used to calculate the theme.
  * Important tag keys - when clicked in the field, you can type the tags you wish to use when calculating a user’s theme, and select the tags from the list below to apply them.
  * Max themes to output - this allows you to set the maximum amount of personalised themes that will be shown. We recommend showing no more than 6 personalised themes, with 1 piece of content from each theme.
  * Number of events before switching recommender - number of events needed before using the recommender (as opposed to using default content).
  * Recommend viewed items - you can select to turn this on by clicking on the on/off slider.
  * Blacklisted email domains - allows you to input the email domain to make the results from the inputted email void, and not pull in any data from these email’s. This is used for staff emails so recommenders don’t misjudge the results of popular searches. You only need to include everything after the ‘@’ to blacklist all results for that domain.
  * Blacklisted event type - this allows you to choose the events for which the blacklisted email is blacklisted for. You can select as many as required by clicking the radio buttons next to the events.

### Content Matcher tab
  * Default max content - this allows you to set the maximum amount of personalised themes that will be shown. We recommend showing no more than 6 personalised themes, with 1 piece of content from each theme.
  * Percentage of personalised content - simply drag the slider from right to left, to display how much personalised content you would like to be displayed. The percentage number will be displayed in a text box to the left of the slider.
  * Include mandatory items - this is content that will always display, regardless of whether default or recommended content exists in the system. Click the slider to toggle this on or off. 
  * Enable content shuffling - this shuffles content before being sent back via the recommender. This is used to avoid users seeing the same content repeatedly. Sometimes avoided as it can be hard for a user to find the same offer twice if there are a lot of recommendations.
  * Inclusions - allows you to fill in a tag and value that will override the recommender in a specific scenario. An example of this is where rules can be defined whereby if event X has occured, content X is returned regardless of the recommended content. You can override a search for Y by recommending Z, if you have a special off on Z on that particular day etc.
  * Low value inclusions - allows you to add facilities by pressing ‘Add New’, to which these overrides the recommender to not display this content.

The progress table to the right of the display informs you what needs to be completed to continue, you can click ‘Save recommender’ to save your changes.
[block:api-header]
{
  "title": "Edit Recommender"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/5667af4-Personalise_-_Edit_Recommender.jpg",
        "Personalise - Edit Recommender.jpg",
        3840,
        2160,
        "#dcbec5"
      ],
      "caption": ""
    }
  ]
}
[/block]
If you want to make changes to your recommender, you can click on the recommender name, and apply the changes following the steps within the add recommender section above.
[block:api-header]
{
  "title": "Test Recommender"
}
[/block]
Test recommender allows you to view the output of the API for any user in the system. There are three variables available here:

  * Visitor ID - used to emulate a visitor.
  * Number of results - number of results the API will return.
  * Content type - choose whether to return text or image content.

Clicking test will use these parameters to show a raw JSON recommender API response.
[block:api-header]
{
  "title": "Rebuild Recommender"
}
[/block]
Recommenders rebuild based on how the config is setup. Clicking “Rebuild Recommender” will force this to rebuild with the latest events and visitors.
[block:api-header]
{
  "title": "Delete Recommender"
}
[/block]
To delete a recommender, click the settings symbol next to the recommender you want to delete and click ‘Delete’. The delete button will only be highlighted if the recommender has been saved.