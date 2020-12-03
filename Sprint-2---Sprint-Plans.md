# The goals for the second sprint were to:
1. Communicate the understanding for how to create entities in the database based on the model classes.
2. Understand the importance of how to add more entities to the database and how to update the database
3. Create as many necessary entities as were needed to manage the information needed by the CRM application.

During this sprint Ken tackled understanding how to add migrations and update the database based on these migrations and communicated these findings with the team. Ken created the product entity to track the items in the inventory and created mock views for the product to conditionally format the display such that only items that were in-stock based on a value in the entity's instance would be displayed to the user.

Sam created the appointment model and scaffolded the database and created views and added relevant information to the dbContext (contactContext) class.

James created the inventory model and scaffolded the database and created the views and added relevant information to the dbContext class.