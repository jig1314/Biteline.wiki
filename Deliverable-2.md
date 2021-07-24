# Biteline

# User Analysis
Our user population are individuals with the following characteristics:
* Purchase groceries
* Wants to reduce food waste
* Charitable
* Have access to the internet

# Task Analysis
The following are tasks that are related to our problem domain. These tasks represent the steps that can be taken to keep track of an individual’s food items and ensure that they don’t unknowingly go to waste.

## **Task #1**: Manage virtual pantry
### _Goal_: The goal of this task to add, edit and remove food items that the user has possession of to the application. The application will use the information for notifications, recipes, etc.
## _Sub-Task_: Add a food item
### Steps:
* Tap add item button
* Take picture of the item
* Enter item's name
* Enter the item's expiration date
* Save the item to the application

## _Sub-Task_: Edit a food item
### Precondition: Add a food item
### Steps:
* Navigate to the items page of the application
* Pick an item listed to edit
* Enter new information and save

## _Sub-Task_: Delete a food item
### Precondition: Add a food item
### Steps:
* Navigate to the items page of the application
* Tap the delete button on the item

## _Sub-Task_: View virtual pantry
### Precondition: Add a food item
### Steps:
* Navigate to the items page of the application
* Items list appear ordered by expiration date

## **Task #2**: Recipe suggestions
### _Goal_: The goal of this task is to view recipe options based on the food items the user has in their virtual pantry
### Precondition: Add food item(s) that have not expired
### Steps:
* Navigate to the Recipes Page of the application
* Select Recipe to cook

## **Task #3**: Expiring food item notifications
### _Goal_: The goal of this task is to receive advanced notification from the application when item(s) in the user’s virtual pantry are going to expire soon.
### Precondition: Add a food item with expiration date included.
### Time Constraints: Notification should be sent at least two days before food items are set to expire.

## **Task #4**: Donate food items
### _Goal_: The goal of this task is to provide information to the user to allow them to donate the food items they will not be able to use before they will expire.
### Precondition: Add food item(s) that have not expired
### Steps:
* Navigate to the Donate page of the application
* Select the Charity center to donate
* Select drop-off location and date

# Domain Analysis
[[https://github.com/ydubuc/swe-6783-group-3/blob/main/project-files/new-entity-relation-diagram.png]]

# Data Gathering
During our observations, we have gathered from the accounts of a family of 9 consisting of 5 adults and 4 adolescents. The family buys groceries multiple times per week with items ranging from fruits, vegetables, dairy products, and meats. These items can usually last a week before they go bad, others can be frozen for a long time. In the case of fruits, and vegetables, they are not always completely consumed before expiring for some of the following reasons:
* Forgetting they have them due to the amount of food stored in 2 fridges, and 3 freezers
* Bought for a recipe that they did not cook due to time constraints
* Items were purchased to try them out and ended up not being very good
* Items were left over from a recipe, but not eaten multiple days after

After observing this family for over a week, we have determined another potential reason that food waste occurs is due to one of the refrigerators being constructed deeper rather than wider, causing perishable items to be pushed to the back where they are easily forgotten. To remediate this situation, our application will help remind people that certain foods are expiring which will improve the chance of being consumed significantly.

Additionally, we conducted an unstructured interview with early career professionals. After presenting the three professionals with the problem description, open-ended questions were asked to gather information on why they normally waste food. Like our earlier findings from the family of nine, the most common reason was that the food items were purchased to cook a recipe but due to schedule the person never cooked the food and forgot about the food items. We believe our application will be able be a good solution for this problem. 

After interviewing another family of 4 with 2 kids, the main reason for food waste was portioning of the food was going wrong. Meals were prepared without measuring them as per consumption and kids won’t eat same food again. Our application can provide recipes with measurements for given number of individuals so food can be prepared accordingly. It will definitely help to cut down food waste. Our application can also provide recipes for kids to utilize more items from the fridge. They were also interested in donating the food rather than wasting it. But due to lack of time they never figured out how to find the donation centers and what are the eligible food items. Our application provides the opportunity to select the nearby donation centers to drop-off eligible food items. 
