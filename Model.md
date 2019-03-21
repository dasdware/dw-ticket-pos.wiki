This page describes the data model used for representing events, tickets and booking operations.

# Basic Types

## Ticket
A `Ticket` is the basic set of data for tickets that can be purchased for an `Event`. A ticket is always immutable and a set of available tickets is chosen when creating a new event. Tickets are stored in a central repository but copied over to the new event. From then on, they belong to the event. The original tickets in the repository can still be changed, but these changes are not reflected in any previously created event.
 - `name: String`: The name of the ticket. Can be something like "Full price" or "Reduced".
 - `price: Integer`: The price of the ticket. This is the amount of money the customer has to pay
   for the ticket.
 - `virtualPrice: Integer`: The virtual price of the ticket that is added to the amount that should
   be in the cash register. This price can be set to `-1`, in which case it is assumed to be the 
   same as `price`. Using a differing virtual price allows the ticket seller to implement reduced
   or free tickets on his or her own costs, while the real price is billed.

# Interfaces
## TicketEntry
This describes actually purchased tickets of a certain ticket type. It mainly contains a reference to the `ticket` and uses it as a template. In addition it knows how many tickets of that type have been purchased in its `count` property.
 - `ticket: Ticket`: Reference to the ticket that is purchased.
 - `count: Integer`: Count of the purchases of this ticket.
 - `price: Integer`: The whole price of the ticket purchase. Normally, that can be calculated from `ticket.price * count`.
 - `virtualPrice: Integer`: The whole virtual price of the ticket purchase. Normally, that can be calculated from `ticket.virtualPrice * count`.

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