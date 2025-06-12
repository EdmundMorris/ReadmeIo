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

## Creating a content block

If you wish to include more detail in your email than exists in the simple variables, you need to add a booking content block into an email node.

To begin the content block you add \{\{#each bookings}}, this will iterate over the booking and add data for the relevant booking to the email. 

You can also use this same principle for bookings, quotes, complaints, enquiries, tasks, or events.

> 📘 To make sure this only outputs one bookings data per email, follow the [Creating Booking/Quote/Enquiry Emails](doc:creating-booking_quote_enquiry-emails) guide and ensure the options for one booking per email are followed.\
> If you do not, it will output the latest only

Under \{\{#each bookings}} you can add the component, these can be things like \{\{#each this.flights}}.

Here you can then add the specific detail of that component, such as:

> Booking class: \{\{this.bookingClass::TBD}}

This will output the words "Booking class: " then the input booking class, unless empty then will output "TBD" (see [Email Builder](doc:email-builder) for more info on placeholder values)

With a component like flights, where data is nested in them (similar to rooms in an accommodation), you can add each level into the block, for example:

> -\{\{#each bookings}}\
> \--\{\{#each this.flights}}\
> \---\{\{#each this.legs}}\
> \----\{\{#each this.segments}}\
> \-----\{\{#each this.segmentPassengers}}

Here is an example which will print the accommodation names on the booking

> -\{\{#each bookings}}\
> \--\{\{#each this.accommodation}}\
> \--\{\{this.name}}\
> \--\{\{/each}}\
> -\{\{/each}}

To find what data is available to use in these blocks, please refer to:\
[Booking Schema](ref:booking-schema-1)\
[Quote Schema](ref:quote-schema-1)\
[Enquiry Schema](ref:enquiry-schema-1)\
[Complaint Schema](ref:complaint-schema-1) 

## Working example

Here is a full example of a flight block and output:

```handlebars
<br> Here's the details of your trip...
{{#each bookings}}
  <p>
  <br> Booking reference: {{this.reference::TBD}}
  {{#each this.flights}}
    <p>
    <br> <b>Flight {{@index_1}} details:</b>
    <br> Airline Locator code(s): {{this.airlineLocatorCodes::TBD}}
    <br> GDS Locator code: {{this.gdsLocatorCode::TBD}}
    <br> Ticket number (component): {{this.ticketNumber::TBD}}
    <br> Booking class: {{this.bookingClass::TBD}}
    {{#each this.legs}}
      {{#each this.segments}}
        <br> &nbsp;&nbsp;<i>Segment {{this.id::TBD}}:</i>
        <br> &nbsp;&nbsp;SequenceNumber: {{this.sequenceNumber::TBD}}
        <br> &nbsp;&nbsp;Direction: {{this.direction::TBD}}
        <br> &nbsp;&nbsp;Flight Number: {{this.flightNumber::TBD}}
        <br> &nbsp;&nbsp;Airline: {{this.airline::TBD}}
        <br> &nbsp;&nbsp;Operating Airline: {{this.operatingAirline::TBD}}
        <br> &nbsp;&nbsp;Departure Airport: {{this.departureAirport.name::TBD}}
        <br> &nbsp;&nbsp;Departure Terminal: {{this.departureTerminal::TBD}}
        <br> &nbsp;&nbsp;Arrival Airport: {{this.arrivalAirport.name::TBD}}
        <br> &nbsp;&nbsp;Arrival Terminal: {{this.arrivalTerminal::TBD}}
        <br> &nbsp;&nbsp;CheckinDate: {{this.checkinDate::TBD}}
        <br> &nbsp;&nbsp;DepartureDate: {{this.departureDate::TBD}}
        <br> &nbsp;&nbsp;ArrivalDate: {{this.arrivalDate::TBD}}
        {{#each this.segmentPassengers}}
          <br> &nbsp;&nbsp;Passenger {{@index_1}}: seat number - {{this.seatNumber::TBD}}, cabin class - {{this.cabinType::TBD}}.
        {{/each}}
        <br>
      {{/each}}
    {{/each}}
    <br>
    {{#each this.componentPassengers}}
      <br> &nbsp;&nbsp;Passenger {{@index_1}} details:
      <br> &nbsp;&nbsp;ID: {{this.id::TBD}};
      <br> &nbsp;&nbsp;Price: {{#if this.price}}{{this.price.numeric::TBD}}{{else}}TBD{{/if}};
      <br> &nbsp;&nbsp;Fare: {{#if this.fare}}{{this.fare.numeric::TBD}}{{else}}TBD{{/if}};
      <br> &nbsp;&nbsp;Cost: {{#if this.cost}}{{this.cost.numeric::TBD}}{{else}}TBD{{/if}};
      <br> &nbsp;&nbsp;Margin: {{#if this.margin}}{{this.margin.numeric::TBD}}{{else}}TBD{{/if}};
      <br> &nbsp;&nbsp;Tax: {{#if this.tax}}{{this.tax.numeric::TBD}}{{else}}TBD{{/if}};
      <br> &nbsp;&nbsp;TicketNumber: {{this.ticketNumber::TBD}};
      <br> &nbsp;&nbsp;FareType: {{this.fareType::TBD}};
    {{/each}}
    <br>
  {{/each}}
  <p>
{{/each}}
<p>
From Inspiretec
```

```text
Hi Travel Retail Ltd ,

This is an email that tests email templates work.

Here's the details of your trip...

Booking reference: FW6VHDZ


Flight 1 details:
Airline Locator code(s): AAA100,AAA101
GDS Locator code: BBB100
Ticket number (component): 1234567890
Booking class: O
  Segment 1.1:
  SequenceNumber: 1
  Direction:
  Flight Number: ED100
  Airline: Ed Airlines
  Operating Airline: Edmundo Air
  Departure Airport: models.booking.Company@e022b34
  Departure Terminal: 6
  Arrival Airport: models.booking.Company@33b15bc
  Arrival Terminal: 1
  CheckinDate: 2022-01-01T00:00
  DepartureDate: 2022-01-01T00:00
  ArrivalDate: 2022-01-01T00:00
  Passenger 1: seat number - 1a, cabin class - Economy.
  Passenger 2: seat number - 1a, cabin class - Economy.

  Segment 1.2:
  SequenceNumber: 2
  Direction:
  Flight Number: AM100
  Airline: Air Morris
  Operating Airline:
  Departure Airport: BCN
  Departure Terminal: 7
  Arrival Airport: LON
  Arrival Terminal: 2
  CheckinDate: 2022-01-01T00:00
  DepartureDate: 2022-01-01T00:00
  ArrivalDate: 2022-01-01T00:00
  Passenger 1: seat number - 2b, cabin class - First.
  Passenger 2: seat number - 2b, cabin class - First.

  Segment 2.1:
  SequenceNumber: 3
  Direction:
  Flight Number: BA100
  Airline: BA
  Operating Airline:
  Departure Airport: LON
  Departure Terminal: 8
  Arrival Airport: NYC
  Arrival Terminal: 3
  CheckinDate:
  DepartureDate: 2022-01-02T00:00
  ArrivalDate: 2022-01-02T00:00
  Passenger 1: seat number - 3c, cabin class - Economy.
  Passenger 2: seat number - 3c, cabin class - Economy.


  Passenger 1 details:
  ID: 1;
  Price: 50.0;
  Fare: 40.0;
  Cost: 35.0;
  Margin: 5.0;
  Tax: 10.0;
  TicketNumber: 1111111;
  FareType: Economy Flex;
  Passenger 2 details:
  ID: 2;
  Price: 50.0;
  Fare: 40.0;
  Cost: 35.0;
  Margin: 5.0;
  Tax: 10.0;
  TicketNumber: 2222222;
  FareType: Economy;


Flight 2 details:
Airline Locator code(s): AAA102,AAA102
GDS Locator code: BBB101
Ticket number (component): 987654321
Booking class: Y
  Segment 3.1:
  SequenceNumber: 4
  Direction:
  Flight Number: AC100
  Airline: AC
  Operating Airline:
  Departure Airport: NYC
  Departure Terminal: 9
  Arrival Airport: LON
  Arrival Terminal: 4
  CheckinDate:
  DepartureDate: 2022-01-20T00:00
  ArrivalDate: 2022-01-20T00:00
  Passenger 1: seat number - 4d, cabin class - First.
  Passenger 2: seat number - 4d, cabin class - First.

  Segment 4.1:
  SequenceNumber: 5
  Direction:
  Flight Number: WJ100
  Airline: WJ
  Operating Airline:
  Departure Airport: LON
  Departure Terminal: 10
  Arrival Airport: BCN
  Arrival Terminal: 5
  CheckinDate:
  DepartureDate: 2022-01-20T00:00
  ArrivalDate: 2022-01-20T00:00
  Passenger 1: seat number - 5e, cabin class - Business.
  Passenger 2: seat number - 5e, cabin class - Business.


  Passenger 1 details:
  ID: 3;
  Price: 150.0;
  Fare: 140.0;
  Cost: 135.0;
  Margin: 5.0;
  Tax: 10.0;
  TicketNumber: 3333333;
  FareType: Economy Flex;
  Passenger 2 details:
  ID: 4;
  Price: 150.0;
  Fare: 140.0;
  Cost: 135.0;
  Margin: 5.0;
  Tax: 10.0;
  TicketNumber: 4444444;
  FareType: Economy;

From Inspiretec
Thanks
Nicky.
```
