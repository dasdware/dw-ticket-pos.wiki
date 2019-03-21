# Model

## Basic Types
### Ticket
 - `name: String`
 - `price: Integer`
 - `realPrice: Integer`

## Interfaces
### TicketEntry
 - `ticket: Ticket`
 - `count: Integer`
 - `price: Integer`
 - `realPrice: Integer`
### TicketEntries
 - `entries: TicketEntry[]`
 - `count: Integer`
 - `price: Integer`
 - `realPrice: Integer`
 



## Overall model structure



```
Event
-> availableTickets: Ticket[]
-> summary: Summary
  -> tickets: SummaryTicket[]
-> bookings: Booking[]
  -> tickets: BookingTicket[] 
```