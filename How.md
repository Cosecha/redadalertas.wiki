## How?

The minimum viable product for this project comes in the form of a mobile accessible web application. This web application will mainly serve two kinds of people:
- Subscribers
- Verifiers

**Subscribers**

These people will simply use the app to subscribe to alerts, and most likely never log on again.

Subscription should only require a phone number, that the system can then confirm with a code to be entered into the web application to verify a number was willingly subscribed by the person owning that phone number.

User Flow:
- User creates account by entering phone number
- Account is created but in 'unverified state'
- User gets a text with confirmation number
- User enters confirmation number to web app
- Account is now verified
- User is now subscribed.
- User can enter more details to improve geo targeting
- User can opt to become a Verifier as well

**Reporters**

These are people that will use the web app more frequently in order to:
- Verify alerts
- Upload media

NOTE: It is possible that people can report through SMS, but that hasn't been mapped out yet. You're welcome to make a flowchart of a possible way to do it.

For this group of people, we *will* need to collect more data to verify identity, and avoid approving a malicious user as a reporter.

**Verifier**

The web application should also have a UI for Verifiers. These will be very few people. The main function of these will be to:
- Export data on raids to share with the public
- Approve Reporters
- Revoke user accounts with malicious behavior
