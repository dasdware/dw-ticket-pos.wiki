This page describes the data model used for representing events, tickets and booking operations.

# Basic Types
## Ticket
 - `name: String`: The name of the ticket. Can be something like "Full price" or "Reduced".
 - `price: Integer`: The price of the ticket. This is the amount of money the customer has to pay
   for the ticket.
 - `virtualPrice: Integer`: The virtual price of the ticket that is added to the amount that should
   be in the cash register. This price can be set to `-1`, in which case it is assumed to be the 
   same as `price`. Using a differing virtual price allows the ticket seller to implement reduced
   or free tickets on his or her own costs, while the real price is billed.

# Interfaces
## TicketEntry
 - `ticket: Ticket`
 - `count: Integer`
 - `price: Integer`
 - `realPrice: Integer`
## TicketEntries
 - `entries: TicketEntry[]`
 - `count: Integer`
 - `price: Integer`
 - `realPrice: Integer`
 



# Overall model structure



```
Event
-> availableTickets: Ticket[]
-> summary: Summary
  -> tickets: SummaryTicket[]
-> bookings: Booking[]
  -> tickets: BookingTicket[] 
```