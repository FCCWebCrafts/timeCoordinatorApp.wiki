# Story

This project was suggested by @codenonprofit, who meets with lots of non-profit stakeholders around the world. It's difficult enough to find a common meeting time between three people's schedules; it's even more difficult when those three people live in different time zones!

Michael requested a tool that allows users to specify the times they will be available, in terms of their local time zone. The app stores everyone's availability and then shows a heat map or some other kind of display that allows the meeting organizer to determine what the best meeting time will be.

## Example:

I am in Vermont (EST), and am trying to schedule a meeting with a friend in Oregon (PST). I know that I am available from 9am- 11am, 2pm - 2:30pm, and 6:30 - 7pm, EST. I log in and submit those time ranges.

My friend logs in and submits her availability - 11am - 2pm, PST.

We actually have an overlap, because she is three hours behind me. After we have both given our availability, the app will show a heat map that says from 2 - 2:30 is the best (and only) time that we can meet. Presto!

## How it works

The app will display the time picker for each user in terms of their local time zone, but the times themselves are saved to the server in UTC. All times are compared in UTC and then displayed in local time zones.

### User stories

1. User logs into their personal account, via email/password or social login. Accounts can be linked.

2. User sees a list of meetings that they are a member of or invited to on their home screen. 

3. User clicks on a meeting and sees more details about that meeting.

4. They can click on a date/time slider to add their available time slots.

5. They can also see when other people are generally available.

Admins:

1. An admin can create a new meeting, set a date, and write a description.

2. Admins can also invite other users, either by searching through a personal 'rolodex' of previous colleagues or by searching by their name/email address in our system.

3. Colleagues who are not using the service yet can be invited via email.

4. The Admin can set a definitive meeting time and notify participants (automatic email) about the meeting time once it is decided.

5. The meeting is held. The next day, the meeting is automatically deleted from the system.

Invitees:

1. A colleague who is not a current member of the service can receive an email invite.

2. By clicking the email invite users are taken to a signup/login with social page. Once they have registered or authenticated with a third party service, they are taken straight to the meeting.

3. They can add their availability as they please.