# The goals for the third sprint were to:
1. Understand and implement foreign keys and how to access and display information from related entities in the views and functions written outside of that entity
2. Begin writing functionalities outside of CRUD operations that could be used to manipulate values of particular instances of an entity and then refactor the views to properly display these changed instances
3. Determine how to properly send mobile alerts through the use of a test email address.
4. Refine the implementation of fields in the models so they better accepted certain inputs
5. Determine how to list appointments in a calendar view.

During this sprint Ken tackled understanding how to send mobile alerts to the users and how to conditionally format whether these alerts should be sent based on values of instances in the contacts entity called preferred method of contact. He reviewed several models to correct display names and error messages and datatypes of fields to more accurately reflect the information that should be captured by these fields and what values to accept. He created functions in the appointments controller to permit the sending of mobile alerts via email and researched the ability to send alerts via text message via APIs created by Twilio and Vonage, but ultimately needed to pay to setup these features. Determined how to adjust appointment instance values to assign an appointment to the waitlist via a set of functions in the appointment controller.

James created the calendar view to illustrate how the scheduler should appear on the home page of the site. James also refined the appointment entity to adjust how appointments captured their appointment times to make it easier to implement these 