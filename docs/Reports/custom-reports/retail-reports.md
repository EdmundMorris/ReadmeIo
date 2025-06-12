---
title: Retail Reports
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
Here is a list of common reports for Retail Travel clients, and how to construct them. 

Where the field in CRM has a specific name, this is included after the more commonly used industry term.

## Sales Report by Booking

Report Type - Booking

Dimensions:

* Booked by user - Author
* Created date - Created
* Departure date - Outbound

Fields:

* Booked by - Author
* Booking Ref - Reference
* Client Name
* Creation date - Created
* Departure date - Outbound
* Total Passenger - Passenger Count
* Product name
* Product code
* Total price - Price
* Total commission - Margin

## Sales Report by Booking Component

Report Type - Booking Component

Dimensions:

* Booked by user - Author
* Created date - Created
* Departure date - Outbound

Fields:

* Booked by - Author
* Booking Ref - Reference
* Client Name
* Creation date - Created
* Departure date - Outbound
* Total Passenger - Passenger Count
* Product name
* Product code
* Supplier code
* Supplier name
* Component price
* Component commission
* Component type - Type

## Debtors Report

Report Type - Booking

Dimensions:

* Payment due date within date range - Due
* Bookings created within date range - Created
* Bookings departing within a date range - Outbound
* Exclude zero balances option - Client Due Non Zero or Paid

Fields:

* Client Name
* Creation date - Created
* Departure date - Outbound
* Due date - Balance Due Date
* Last modified date - Modified
* Total Paid - Paid
* Total Price - Price
* Total Outstanding - Client Due
* Booking Ref - Reference

## Creditors Report

Report Type -  Booking Component

Dimensions:

* Payment due date within date range - Due
* Bookings created within date range - Created
* Bookings departing within a date range - Outbound
* Exclude zero balances option - Component Balance Due Non Zero
* Supplier - Supplier Code

Fields:

* Client Name
* Supplier name
* Supplier code
* Supplier reference
* Creation date - Created
* Departure date - Outbound
* Last modified date 
* Due date - Component Due Date
* Total Paid
* Total commission - Component Margin
* Total VAT - Component Tax
* Total Price - Component Price
* Total Outstanding - Component Due
* Booking Ref - Reference

## Receipts / Banking Report

Report Type -  Booking Receipt

Dimensions:

* Created date - Created

Fields:

* Customer Ref - Client Reference
* Date created - Date
* Booking Reference
* Receipt type - Type
* Amount - Value
* Comment
* Bank Account

## Supplier Payments Report

Report Type - Supplier Payment

Dimensions:

* Date range - Created Date
* Supplier - Supplier Code
* If it's paid date range would be paid date - Paid Date
* If it's unpaid your date range would be due date - Due Date

Fields:

* Supplier - Supplier Name
* Supplier Ref - Supplier Reference
* Departure date - Outbound Date
* Lead name - Lead Passenger
* Due Date - Due Date
* Component type - Component Type
* Amount
* Commission
* Vat Value
* Vat Code
* Net Value
* Customer Ref - Client Reference
* Booking Ref - Booking Reference
* Bank Account 

## BSP Report (Flight Report)

Report Type - Booking Component

Dimensions:

* Date range - Created
* Supplier - Supplier Code
* Paid / Not paid - Paid

Fields:

* Ticket number - Flight Ticket Number
* Value excluding tax
* Tax value - Component Tax
* Commission - Component Margin
* Net Value
* Booking Reference - Reference
* Due date - Component Due Date
* Client name
* Lead Passenger name 
* Passenger names - Component Passengers
* Supplier - Supplier Name / Code
* Number of passengers associated with the component - Component Passenger Count
* Revenue for the component - Component Price

## ABTA Report by Booking

Report - Booking

Dimensions:

* One or more suppliers - Supplier Code
* Within a date range  - Created Date

Fields:

* Booking reference - Reference
* Created date - Created
* Departure date - Outbound
* Number of passengers - Passenger Count
* Revenue - Price 

## ABTA Report by Booking Component

Report - Booking Component

Dimensions:

* One or more suppliers - Supplier Code
* Within a date range  - Created Date

Fields:

* Booking reference - Reference
* Created date - Created
* Departure date - Outbound
* Number of passengers - Component Passenger Count
* Revenue - Component Price
