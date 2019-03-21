# Model
## Overall model structure
```
Event
-> availableTickets: Ticket[]
-> summary: Summary
  -> tickets: SummaryTicket[]
-> bookings: Booking[]
  -> tickets: BookingTicket[] 
```