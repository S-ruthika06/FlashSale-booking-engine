Functional requirements:

1. the user can login and signup
2. the user can view the different event and available seats
3. the user holds a seat
4. the user pays within 5 mins or seat is released

out of scope: profile analytics for offers for the frequent customer
  
Non functional requirements:

1. consistency over availabilty, seat list can be a sec out of date but booking cant be
2. low latency for fast booking
3. scalable to support millions  of users surging at once
4. fault tolerance, if app restarts no confirmed booking is lost
5. rate limiting, 5 hold attempts per user per min
  
out of scope: seat list caching, protection in front of server

Core Entities:
Entity	  Main fields	                                                   Stored in
User      id, name, email, password hash	                               PostgreSQL
Event	    id, name, start time, total seats	                             PostgreSQL
Seat	    id, event id, seat number, status	                             PostgreSQL
Booking	  id, user id, event id, status, created at	                     PostgreSQL
Payment	  id, booking id, amount, status, idempotency key, created at	   PostgreSQL
Seathold	event id + seat id → user id, expires in 5 min	                 Redis
bookingseat  booking id,seat id                                          PostgreSQL

High level design
<img width="892" height="402" alt="image" src="https://github.com/user-attachments/assets/d562ca1f-6d15-4729-bad4-c8e51e519b00" />

