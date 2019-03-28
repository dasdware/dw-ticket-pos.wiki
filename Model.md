This page describes the data model used for representing events, tickets and booking operations.

# Basic Types

## Ticket
A `Ticket` is the basic set of data for tickets that can be purchased for an `Event`. A ticket is always immutable and a set of available tickets is chosen when creating a new event. Tickets are stored in a central repository but copied over to the new event. From then on, they belong to the event. The original tickets in the repository can still be changed, but these changes are not reflected in any previously created event.
 - `name: String` - The name of the ticket. Can be something like "Full price" or "Reduced".
 - `price: Integer` - The price of the ticket. This is the amount of money the customer has to pay
   for the ticket.
 - `virtualPrice: Integer` - The virtual price of the ticket that is added to the amount that should
   be in the cash register. This price can be set to `-1`, in which case it is assumed to be the 
   same as `price`. Using a differing virtual price allows the ticket seller to implement reduced
   or free tickets on his or her own costs, while the real price is billed.

# Interfaces
## TicketEntry
This describes actually purchased tickets of a certain ticket type. It mainly contains a reference to the `ticket` and uses it as a template. In addition it knows how many tickets of that type have been purchased in its `count` property.
 - `ticket: Ticket` - Reference to the ticket that is purchased.
 - `count: Integer` - Count of the purchases of this ticket.
 - `price: Integer` - The whole price of the ticket purchase. Can be calculated from `ticket.price * count`.
 - `virtualPrice: Integer` - The whole virtual price of the ticket purchase. Can be calculated from `ticket.virtualPrice * count`.

## TicketEntries
This describes the actually purchased tickets over all available ticket types. How many tickets are actually bought per type can be seen in the `entries` list.
 - `entries: TicketEntry[]` - The tickets that were purchased per available ticket type.
 - `price: Integer` - The overall price of tickets in this purchase. Can be calculated by summing up the `price` of all `entries`.
 - `virtualPrice: Integer` - The overall virtual price of tickets in this purchase. Can be calculated by summing up the `virtualPrice` of all `entries`.

# Overall model structure
## Event
The central element that will mostly be worked with. An event has a number of available `Ticket`s which are assigned (and copied to the event) during creation and will not change from thereon. After that, `Booking`s can be added to the event. After a booking has been added, it cannot be modified any more.
 - `name: String` - The name (or title) of the event.
 - `timestamp: DateTime` - Date and time when the event takes place.
 - `availableTickets: Ticket[]` - The tickets that are available for the event. They are owned by the event and cannot be changed after the event has been created.
 - `summary: Summary` - A summary containing aggregated statistics from all `bookings` within the event.
 - `bookings: Booking[]` - The list of bookings that have been committed to the event.
 - `createBooking(): Booking` - Creates a new booking. Once the booking is completed, it can be committed to the event permanently by calling `Booking.commit()`.

## Summary [implements TicketEntries]
Summarizes all `Booking`s of the `event` the summary belongs to. From the outside it looks like a `TicketEntries` collection, but it cannot be manipulated. For example, the `price` of the summary is the sum of alle `price`s from all `bookings` of the event.
 - `event: Event`
 - `entries: SummaryTicket[]`
 - `price: Integer`
 - `virtualPrice: Integer`

## SummaryTicket [implements TicketEntry]
 - `ticket: Ticket`
 - `count: Integer`
 - `price: Integer`
 - `virtualPrice: Integer`

## Booking [implements TicketEntries]
 - `entries: SummaryTicket[]`
 - `price: Integer`
 - `virtualPrice: Integer`
 - `commit(): void`

## BookingTicket [implements TicketEntry]
 - `ticket: Ticket`
 - `count: Integer`
 - `price: Integer`
 - `virtualPrice: Integer`