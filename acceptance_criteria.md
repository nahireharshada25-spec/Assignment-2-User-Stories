# Acceptance Criteria

## US-1: Registration
Given: Student is on the registration page.
When: Valid name, email, roll number and password are submitted.
Then: Account is created and success message is shown.

## US-1: Negative
Given: Student is on the registration page.
When: An already registered email is submitted.
Then: Email already registered message is shown.

## US-2: Login
Given: Student has a registered account.
When: Correct credentials are entered.
Then: Student is logged in and dashboard opens.

## US-2: Negative
Given: Student has a registered account.
When: Wrong password is entered.
Then: Error message is shown and access is denied.

## US-3: View Events
Given: Student is logged in.
When: Events page is opened.
Then: Upcoming events with date and venue are displayed.

## US-4: Register for Event
Given: Student is logged in and event is open.
When: Student clicks Register.
Then: Participation is saved with Pending status.

## US-5: Add Event
Given: Admin is logged in.
When: Valid event details are submitted.
Then: Event is added to the events list.

## US-6: Approve Participation
Given: Student has registered for an event.
When: Admin approves the request.
Then: Student status changes to Approved.

## US-7: Reports
Given: Faculty coordinator is logged in.
When: Participation report is opened.
Then: Number of participants per event is displayed.

## US-8: Cancel Registration
Given: Student is registered for an event.
When: Student clicks Cancel registration.
Then: Registration is removed and place is freed.
