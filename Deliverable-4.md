# Biteline

# Computer Prototype
URL: https://biteline.azurewebsites.net/

# Paper Prototype Evaluation Results
## Task 1: Add an item 
One user was confused about the wording of the “Add item” button after entering the information of a new item, as it may seem like it leads to adding another new item instead of completing the task of adding a single new item. Their suggestion was to change the button label to “Done”. 
users, it took a little bit longer to notice the button as it was not obvious to them what the dots were for. 

## Task 3: Delete an item 
Although users had to learn about the interaction with the three dots button, once they knew what it was, they said it was a good compromise of functionality and space. During the analysis, I noticed that there is no quantity indication on the items panel which reflects the changes to the item; this could be something that can be improved for the final design. Lastly, some of the item’s fields being grayed out while editing the item suggest that they are not able to be changed, but perhaps they should be due to users entering the wrong information when they added it. 

## Task 4: Receive recipe suggestions 

One user suggested adding a hint label inside the input box that could say something like “Type item names...” which would disappear after the first character is entered. Another suggestion was about the vertically scrolling bars on the right side of each panel that would lead to frustrations because there are too few recipe suggestions displayed at once. The suggestion was to remove the scrolling bars and add a “View More” button that would lead to a new page where we could have more room to display each recipe. Although this is beyond the scope of our application, it would be a feature that we could investigate for future versions. 

## Task 5: Get the recipe’s information 
This suggestion was for the actual recipe page where the information is displayed. All our users suggested to split the view vertically rather than horizontally so that the ingredients and instructions are displayed side by side and more information about the steps can be seen at once. 

## Task 6: Find local food donation centers 
The users were not sure what else they were supposed to do after getting the results, which may lead them to think they missed something, but they were using the application correctly. As a suggestion from observing them, we could improve our design by adding a text label to make sure they understand that after finding the donation centers, they simply need to drive there with the food they are donating. 

# Computer Prototype design process
Based on the analysis from the paper prototype, the decision was made to change the verbiage of the button that commits the adding of a new item to the list from “Add Item” to “Submit Item”. The decision was made to allow the users to change all field when in edit mode, not just the quantity. The decision was made to add placeholder text to the search box for the recipe suggestions to help the user know what the field is for. Also, we added validation so only items within the Item List for the user will be available for searching. The decision was made to remove the recipe details page, in lieu of using the source website for the recipe. We received feedback that the spacing of the recipe is not ideal. But, since the recipes we will be displaying will have varying details and thus varying layout requirements, it was smarted to just allow the users to see the recipe details in the way it was intended by the author of the recipe. Due to time constraints and the scope of this prototype, the decision was made to remove the map on the right side of the screen. Instead the search results will provide a description of the location of the food donation center as well as a link to the center’s website. 

# Computer Prototype Evaluation
## Task 1: Add an item 
Some users thought the behavior after submitting a new item should bring them back to the home page where the popular recipes are shown. As it currently is, the submit button clears the fields so other items can be added without having to tap Add Item for each consecutive item. We will take this feedback into consideration for future versions of the application where settings can be toggled for certain behaviors. 

## Task 4: Get recipe suggestions 
Some users thought of changing the background of the text input box to make it stand out. Some users also thought that moving the recipe suggestions section on top of the popular recipes section would make it much easier to notice because they felt there was a lack of divide between the two sections. 

## Overall 
One user thought the contrast of the navigation bar was difficult to read, he suggested changing the colors in order to make it easier. 

# Computer Prototype redesign 
Based on the feedback about the recipe suggestion and popular recipe section, we switched the order of the section on the page, so the recipe suggestions are on top, and the text box and results serve as a more visual divide between sections. Based on the overall feedback about the navigation bar test, we updated the font to be bolder and provide a better contrast for the users. 