# Use case descriptions (UC-01 to UC-08)


The following use cases outline the desired StudySpace system. The Figma prototype demonstrates selected flows using fictional seats, fictional timetable holds and preset scenarios.

### UC-01 Find seats «include» UC-02, UC-06, UC-08

**Actor** Student

**Precondition** Student has opened StudySpace; seat catalogue is available.

**Main flow**

1. The student chooses a date, start time and duration, then selects any preferences for a quiet area or a power outlet.
2. The student clicks on Find seats.
3. StudySpace checks the session (UC-06).
4. Where step-free access is required, StudySpace applies the eligibility filter (UC-07).
5. StudySpace checks the eligible seats (UC-08) and ranks the available seats (UC-02).
6. The results will display the selected session, seat's position and characteristics, booked or free status and the remaining number of seats.

**Extension point** Eligibility filter, prior to step 5. UC-07 applies when Require step-free access is selected.

**Alternate flows**

**3a. Invalid session** StudySpace displays a message explaining why the session is invalid, keeps the date and time controls available and hides the Reserve buttons.

**6a. No free seats** StudySpace will display “No seats available for this session,” will display any eligible Booked seats and allow the student to change the session.

**Postcondition** No reservations are changed as a result of the search.

### UC-02 Rank available seats (included by UC-01)

**Triggered by** UC-01 Find seats.

**Precondition** StudySpace has checked the availability of the eligible seats for a valid session.

**Main flow**

1. StudySpace tallies the number of the student's preferences that apply to each free seat.
2. Sorts free seats from most matches to fewest and sorts seats with the same number of matches by seat ID. Booked seats are shown after the free seats.
3. If the top free seat meets at least one of the preferences picked by the student, StudySpace labels it Best match and states which preferences it fulfils.

**Alternate flows**

**3a. No match** If no free seat has a selected preference, then no Best match label is displayed.

**Postcondition** The seats are ranked for the search results, with a reason for the best match when one is available.

### UC-03 Reserve a seat «include» UC-06, UC-08

**Actor** Student

**Precondition** The results contain a free seat for a valid session.

**Main flow**

1. The student selects Reserve next to the seat.
2. StudySpace displays the seat, date, and start and end time of the session.
3. The student clicks on Confirm.
4. StudySpace verifies that the session is still valid (UC-06).
5. StudySpace checks that the seat is free (UC-08), there is no overlapping booking and any selected step-free requirement is met.
6. StudySpace saves the booking, shows a success message and adds the booking to My reservations.

**Alternate flows**

**3a. Student goes back** StudySpace returns the student to the results without creating a booking.

**4a. Session is invalid** StudySpace tells the user what the problem is and brings the student back to the selection of sessions.

**5a. Seat is no longer free** StudySpace displays “This seat is no longer available” and returns the student to the results to select another seat.

**5b. Student has an overlapping booking** StudySpace displays “You already have a reservation during this time” and offers the student to change time.

**5c. Seat requires stairs** When a step-free access is requested, StudySpace tells the student that the seat needs stairs, and returns the student to the step-free results.

**Postcondition** After successful confirmation, there is one new reservation and the seat is Booked for that time. No reservation is created in any of the alternate flows.

### UC-04 View reservations

**Actor** Student

**Precondition** The student can open My reservations.

**Main flow**

1. Student clicks My reservations.
2. Student reservations on StudySpace are arranged in order of date and then by start time, and are stated with the seat ID, location, date and time.

**Alternate flows**

**2a. No reservations** StudySpace shows “You have no reservations.”

**Postcondition** Viewing reservations leaves them unchanged.

### UC-05 Cancel a reservation

**Actor** Student

**Precondition** The student has a reservation listed in My reservations.

**Main flow**

1. The student selects Cancel next to their reservation.
2. StudySpace displays the details of the reservation.
3. The student clicks on Confirm.
4. StudySpace confirms the cancellation, and removes the booking from My reservations.

**Alternate flows**

**3a. Student goes back** The confirmation is closed and the student's reservation remains.

**Postcondition** The reservation is cancelled. The seat is Free for that time if no other reservation or timetable hold overlaps it.

### UC-06 Validate session (included by UC-01 and UC-03)

**Triggered by** UC-01 Find seats or UC-03 Reserve a seat.

**Precondition** A date, start time and duration were given.

**Main flow**

1. StudySpace will check that the date is today or one of the next 6 days.
2. Determines if start time is on the hour or half hour and after the current time.
3. Confirms that the length of time is 30, 60, 90 or 120 minutes and works out the end time.
4. It checks that the whole session is within the opening hours (08:00 to 20:00).

**Alternate flows**

**Invalid session** StudySpace will identify the rule that the proposed session does not meet.

**Postcondition** If it's a valid session, it can be continued with a search or booking confirmation.

### UC-07 Require step-free access «extend» UC-01

**Triggered by** UC-01 Find seats.

**Condition** The student selects the Require step-free access option before clicking Find seats.

**Extension point** Eligibility filter in UC-01, which is called before checking seat availability.

**Main flow**

1. StudySpace does not include seats that require stairs (such as seat B-01 in the Birch Reading Room).
2. The search is continued with the remaining seats for the results and the free-seat count.

**Alternate flows**

**2a. No step-free seats are free** StudySpace displays “No step-free seats are available for this session” and keeps the date and time controls available.

**Postcondition** Only step-free seats are valid for the search results and the free-seat count.

### UC-08 Check seat availability (included by UC-01 and UC-03)

**Supporting actor** Campus Timetable, which provides scheduled holds.

**Triggered by** UC-01 Find seats or UC-03 Reserve a seat.

**Precondition** The session has been validated in UC-06.

**Main flow**

1. StudySpace reads the current reservations and the campus timetable holds for that seat and compares them to the time chosen.
2. If there is a reservation or hold for any part of the session, it will be reported as Booked. Otherwise, it will state Free.
3. If a reservation or hold ends exactly when the session starts, or starts exactly when the session ends, it does not constitute an overlap.

**Alternate flows**

**2a. Seat becomes unavailable** If the seat is Booked at confirmation, it will be resolved by UC-03.

**Postcondition** The flow that represents the search or booking has the current availability of the seat.
