# Requirements


The functional requirements will describe the purpose of the StudySpace system while non-functional requirements describe how reviewers should be able to access and use the Figma prototype. The prototype demonstrates selected workflows using fictional seat data and preset scenarios. Live timetable integration, validation of dates and times, and permanent reservation storage are outside the prototype’s scope.

### 2.1 Functional requirements

| ID | Name | Requirement | Acceptance rule |
| --- | --- | --- | --- |
| FR-01 | Search for available seats | The system shall let a student search for seats by entering a date, start time and duration. | The results should show every seat with its location and features (quiet, power, step-free), its status (Free or Booked), and the number of free seats. |
| FR-02 | Validate the session | The system shall accept only valid sessions. | A session is valid when: • the date is between today and 6 days from today; • it starts on the hour or half hour; • it lasts 30, 60, 90 or 120 minutes; • it falls between 08:00 and 20:00; • it starts later than the current time. For an invalid session, the system shows the reason and offers no Reserve button. |
| FR-03 | Recommend a seat | The system shall recommend the free seat that best matches the student's preferences. | Free seats are ranked by how many of the chosen preferences (quiet, power) they match. Ties are ordered by seat ID. The top seat is labelled "Best match" with the reason, but only if it matches at least one preference. |
| FR-04 | Apply the step-free requirement | When the student ticks "Require step-free access", the system shall show only seats that can be reached without stairs. | Seats that need stairs are removed from the results and from the free count. A reservation for such a seat is rejected at confirmation. |
| FR-05 | Reserve a seat | The system shall let a student reserve a free seat after confirming the details. | The confirmation shows the seat, date and time. On Confirm, the system shows a success message, adds the booking to My reservations, and marks the seat Booked for that interval. On Go back, nothing changes. |
| FR-06 | Prevent overlapping reservations | The system shall not allow double bookings. | A reservation is rejected with a warning, and no booking is created, if either: (a) the seat is already booked for any part of the interval, or (b) the student already has another booking at an overlapping time. Back-to-back bookings, such as 10:00–11:00 then 11:00–12:00, are allowed. |
| FR-07 | View my reservations | The system shall show the student's own reservations. | Each reservation shows the seat ID, location, date and time, sorted by date and then by start time. If there are none, the page shows "You have no reservations." |
| FR-08 | Cancel a reservation | The system shall let a student cancel their own reservation after confirming. | The confirmation shows the booking. On Confirm, the booking is removed from My reservations and the seat becomes Free again for that interval. On Go back, the booking stays. |

### 2.2 Non-functional requirements

| ID | Requirement | Acceptance rule |
| --- | --- | --- |
| NFR-01 | Prototype access | The Figma presentation link opens the starter screen for reviewers. |
| NFR-02 | Control labels | Reserve, Go back, Confirm reservation and Cancel are visible and clearly labelled. |
| NFR-03 | Small-screen layout | The planned 360 px mobile frame fits without horizontal scrolling. The main flow is usable. |
| NFR-04 | Navigation clarity | Back, Cancel and restart each return to the intended screen or demo state. |
| NFR-05 | Clear feedback | Success, validation, conflict and cancellation states each show a clear message. |
| NFR-06 | Demo data transparency | Clearly label fictional seat data and preset scenarios in the Figma prototype |
