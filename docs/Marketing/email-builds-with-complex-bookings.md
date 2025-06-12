---
title: Email Builds with Complex Bookings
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
Inside the [Email Builder](doc:email-builder) the variables shown are the most commonly used and can be easily inserted into a basic email template.

However, if you wish to set up emails with more complex data, you can do so by following this guide.
[block:api-header]
{
  "title": "Creating a content block"
}
[/block]
If you wish to include more detail in your email than exists in the simple variables, you need to add a booking content block into an email node.

To begin the content block you add {{#each bookings}}, this will iterate over the booking and add data for the relevant booking to the email. 

You can also use this same principle for bookings, quotes, complaints, enquiries, tasks, or events.
[block:callout]
{
  "type": "info",
  "body": "To make sure this only outputs one bookings data per email, follow the [Creating Booking/Quote/Enquiry Emails](doc:creating-booking_quote_enquiry-emails) guide and ensure the options for one booking per email are followed.\nIf you do not, it will output the latest only"
}
[/block]
Under {{#each bookings}} you can add the component, these can be things like {{#each this.flights}}.

Here you can then add the specific detail of that component, such as:

>Booking class: {{this.bookingClass::TBD}}

This will output the words "Booking class: " then the input booking class, unless empty then will output "TBD" (see [Email Builder](doc:email-builder) for more info on placeholder values)

With a component like flights, where data is nested in them (similar to rooms in an accommodation), you can add each level into the block, for example:
>-{{#each bookings}}
>--{{#each this.flights}}
>---{{#each this.legs}}
>----{{#each this.segments}}
>-----{{#each this.segmentPassengers}}

Here is an example which will print the accommodation names on the booking
>-{{#each bookings}}
>--{{#each this.accommodation}}
>--{{this.name}}
>--{{/each}}
>-{{/each}}

To find what data is available to use in these blocks, please refer to:
[Booking Schema](ref:booking-schema-1) 
[Quote Schema](ref:quote-schema-1) 
[Enquiry Schema](ref:enquiry-schema-1) 
[Complaint Schema](ref:complaint-schema-1) 
[block:api-header]
{
  "title": "Working example"
}
[/block]
Here is a full example of a flight block and output:
[block:code]
{
  "codes": [
    {
      "code": "<br> Here's the details of your trip...\n{{#each bookings}}\n  <p>\n  <br> Booking reference: {{this.reference::TBD}}\n  {{#each this.flights}}\n    <p>\n    <br> <b>Flight {{@index_1}} details:</b>\n    <br> Airline Locator code(s): {{this.airlineLocatorCodes::TBD}}\n    <br> GDS Locator code: {{this.gdsLocatorCode::TBD}}\n    <br> Ticket number (component): {{this.ticketNumber::TBD}}\n    <br> Booking class: {{this.bookingClass::TBD}}\n    {{#each this.legs}}\n      {{#each this.segments}}\n        <br> &nbsp;&nbsp;<i>Segment {{this.id::TBD}}:</i>\n        <br> &nbsp;&nbsp;SequenceNumber: {{this.sequenceNumber::TBD}}\n        <br> &nbsp;&nbsp;Direction: {{this.direction::TBD}}\n        <br> &nbsp;&nbsp;Flight Number: {{this.flightNumber::TBD}}\n        <br> &nbsp;&nbsp;Airline: {{this.airline::TBD}}\n        <br> &nbsp;&nbsp;Operating Airline: {{this.operatingAirline::TBD}}\n        <br> &nbsp;&nbsp;Departure Airport: {{this.departureAirport.name::TBD}}\n        <br> &nbsp;&nbsp;Departure Terminal: {{this.departureTerminal::TBD}}\n        <br> &nbsp;&nbsp;Arrival Airport: {{this.arrivalAirport.name::TBD}}\n        <br> &nbsp;&nbsp;Arrival Terminal: {{this.arrivalTerminal::TBD}}\n        <br> &nbsp;&nbsp;CheckinDate: {{this.checkinDate::TBD}}\n        <br> &nbsp;&nbsp;DepartureDate: {{this.departureDate::TBD}}\n        <br> &nbsp;&nbsp;ArrivalDate: {{this.arrivalDate::TBD}}\n        {{#each this.segmentPassengers}}\n          <br> &nbsp;&nbsp;Passenger {{@index_1}}: seat number - {{this.seatNumber::TBD}}, cabin class - {{this.cabinType::TBD}}.\n        {{/each}}\n        <br>\n      {{/each}}\n    {{/each}}\n    <br>\n    {{#each this.componentPassengers}}\n      <br> &nbsp;&nbsp;Passenger {{@index_1}} details:\n      <br> &nbsp;&nbsp;ID: {{this.id::TBD}};\n      <br> &nbsp;&nbsp;Price: {{#if this.price}}{{this.price.numeric::TBD}}{{else}}TBD{{/if}};\n      <br> &nbsp;&nbsp;Fare: {{#if this.fare}}{{this.fare.numeric::TBD}}{{else}}TBD{{/if}};\n      <br> &nbsp;&nbsp;Cost: {{#if this.cost}}{{this.cost.numeric::TBD}}{{else}}TBD{{/if}};\n      <br> &nbsp;&nbsp;Margin: {{#if this.margin}}{{this.margin.numeric::TBD}}{{else}}TBD{{/if}};\n      <br> &nbsp;&nbsp;Tax: {{#if this.tax}}{{this.tax.numeric::TBD}}{{else}}TBD{{/if}};\n      <br> &nbsp;&nbsp;TicketNumber: {{this.ticketNumber::TBD}};\n      <br> &nbsp;&nbsp;FareType: {{this.fareType::TBD}};\n    {{/each}}\n    <br>\n  {{/each}}\n  <p>\n{{/each}}\n<p>\nFrom Inspiretec",
      "language": "handlebars"
    }
  ]
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "Hi Travel Retail Ltd ,\n\nThis is an email that tests email templates work.\n\nHere's the details of your trip...\n\nBooking reference: FW6VHDZ\n\n\nFlight 1 details:\nAirline Locator code(s): AAA100,AAA101\nGDS Locator code: BBB100\nTicket number (component): 1234567890\nBooking class: O\n  Segment 1.1:\n  SequenceNumber: 1\n  Direction:\n  Flight Number: ED100\n  Airline: Ed Airlines\n  Operating Airline: Edmundo Air\n  Departure Airport: models.booking.Company@e022b34\n  Departure Terminal: 6\n  Arrival Airport: models.booking.Company@33b15bc\n  Arrival Terminal: 1\n  CheckinDate: 2022-01-01T00:00\n  DepartureDate: 2022-01-01T00:00\n  ArrivalDate: 2022-01-01T00:00\n  Passenger 1: seat number - 1a, cabin class - Economy.\n  Passenger 2: seat number - 1a, cabin class - Economy.\n\n  Segment 1.2:\n  SequenceNumber: 2\n  Direction:\n  Flight Number: AM100\n  Airline: Air Morris\n  Operating Airline:\n  Departure Airport: BCN\n  Departure Terminal: 7\n  Arrival Airport: LON\n  Arrival Terminal: 2\n  CheckinDate: 2022-01-01T00:00\n  DepartureDate: 2022-01-01T00:00\n  ArrivalDate: 2022-01-01T00:00\n  Passenger 1: seat number - 2b, cabin class - First.\n  Passenger 2: seat number - 2b, cabin class - First.\n\n  Segment 2.1:\n  SequenceNumber: 3\n  Direction:\n  Flight Number: BA100\n  Airline: BA\n  Operating Airline:\n  Departure Airport: LON\n  Departure Terminal: 8\n  Arrival Airport: NYC\n  Arrival Terminal: 3\n  CheckinDate:\n  DepartureDate: 2022-01-02T00:00\n  ArrivalDate: 2022-01-02T00:00\n  Passenger 1: seat number - 3c, cabin class - Economy.\n  Passenger 2: seat number - 3c, cabin class - Economy.\n\n\n  Passenger 1 details:\n  ID: 1;\n  Price: 50.0;\n  Fare: 40.0;\n  Cost: 35.0;\n  Margin: 5.0;\n  Tax: 10.0;\n  TicketNumber: 1111111;\n  FareType: Economy Flex;\n  Passenger 2 details:\n  ID: 2;\n  Price: 50.0;\n  Fare: 40.0;\n  Cost: 35.0;\n  Margin: 5.0;\n  Tax: 10.0;\n  TicketNumber: 2222222;\n  FareType: Economy;\n\n\nFlight 2 details:\nAirline Locator code(s): AAA102,AAA102\nGDS Locator code: BBB101\nTicket number (component): 987654321\nBooking class: Y\n  Segment 3.1:\n  SequenceNumber: 4\n  Direction:\n  Flight Number: AC100\n  Airline: AC\n  Operating Airline:\n  Departure Airport: NYC\n  Departure Terminal: 9\n  Arrival Airport: LON\n  Arrival Terminal: 4\n  CheckinDate:\n  DepartureDate: 2022-01-20T00:00\n  ArrivalDate: 2022-01-20T00:00\n  Passenger 1: seat number - 4d, cabin class - First.\n  Passenger 2: seat number - 4d, cabin class - First.\n\n  Segment 4.1:\n  SequenceNumber: 5\n  Direction:\n  Flight Number: WJ100\n  Airline: WJ\n  Operating Airline:\n  Departure Airport: LON\n  Departure Terminal: 10\n  Arrival Airport: BCN\n  Arrival Terminal: 5\n  CheckinDate:\n  DepartureDate: 2022-01-20T00:00\n  ArrivalDate: 2022-01-20T00:00\n  Passenger 1: seat number - 5e, cabin class - Business.\n  Passenger 2: seat number - 5e, cabin class - Business.\n\n\n  Passenger 1 details:\n  ID: 3;\n  Price: 150.0;\n  Fare: 140.0;\n  Cost: 135.0;\n  Margin: 5.0;\n  Tax: 10.0;\n  TicketNumber: 3333333;\n  FareType: Economy Flex;\n  Passenger 2 details:\n  ID: 4;\n  Price: 150.0;\n  Fare: 140.0;\n  Cost: 135.0;\n  Margin: 5.0;\n  Tax: 10.0;\n  TicketNumber: 4444444;\n  FareType: Economy;\n\nFrom Inspiretec\nThanks\nNicky. ",
      "language": "text"
    }
  ]
}
[/block]