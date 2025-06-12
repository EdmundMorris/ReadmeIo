---
title: Pages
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
[block:api-header]
{
  "title": "Add/Edit/Archive a Page"
}
[/block]
To add a page to the CMS, click the parent node of the page you wish to create and click add child page. From here you have five options:
  * Page Name - the page name used in Holistic
  * Relative Path - this is used to construct the URL for the page, so an “ About Us” page may be “/aboutus” in the relative path, this would appear as http://myurl.com/aboutus as the URL. 
  * Absolute Path - this is for information only
  * Template - here you can select the Jade template to use for the page (see below for more info on templates).

You can edit a page by clicking the edit page button, this uses the same dialogue as above.

You can archive a page by clicking the archive page button, this will also delete all child pages of that node.

[block:api-header]
{
  "title": "Adding Content"
}
[/block]
When editing a page, the nodes available on a page are taken from the template. There are multiple types of node including:
  * Plain Text - plain text node which does not use any formatting
  * Markdown - see below
  * HTML - a HTML node without markdown support

[block:api-header]
{
  "title": "Markdown Nodes"
}
[/block]
If a markdown node is present, a user is presented with a simple Markdown WYSIWYG editor. Here you can use normal markdown, HTML or the tools in the editor to fill the node.

The options in the editor include:

## Edit
  * Undo/redo
  * Cut/copy/paste
  * Select all

##Format
  * Bold/italic/underline/strikethrough/superscript/subscript
  * Heading 1/2/3/4/5/6
  * Blocks - paragraph/blockquote/div/pre
  * Alignment

##Insert
  * Video (Including source/alt-source/poster/dimensions)
  * Image (Including URL/text/title/target)
  * Horizontal line
  * Link
  * Table (Including general table editing options)

##Tools
  * Source code view
[block:api-header]
{
  "title": "Images"
}
[/block]
Images can be added in the following ways:
  * External links in HTML or Markdown
  * Using the “Copy link” button in the Content Manager, and pasted in a node
  * Adding images via the Markdown Editor

[block:api-header]
{
  "title": "Video"
}
[/block]
Videos can be added in the following ways:
  * External links in HTML or Markdown
  * Adding videos via the Markdown Editor