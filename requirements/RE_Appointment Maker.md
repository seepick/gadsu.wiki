
# Description

## Need

* There are several clients, i've got only some spare time, and i want to make appointments with those clients for those time slots
* I dont want to contact and agree with each client a new date, there should be some "global" possibility for all clients to do that
* Change from pull (when have you got time?) to push (you tell me when you've got time); this leads to a more relaxed way of getting a date (people have to come themselves)

## Solution

* Provide an online interface which shows all possible dates, and clients can register themselves
* I enter regularly (monthly?) new possible dates, whereas it could be possible that i cancel or add new dates during the month as well
* Dedicated clients (those marked with a special flag to receive notifications) should get notified on "date changes"

# Implementation

## Technical

Use __doodle__ for that.

## Notes

* Do not only offer a JourFix (fixed day of the week) but change in regularly, as maybe some people got time on different days
* Do 2 to 4 appointments a day, calculate 30min in between
