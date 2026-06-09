# Scenario: A Day in the Life of Elena

**Morning:** Elena opens the small community kitchen where volunteers prepare meals for local families. A volunteer asks how many lunches need to be packed today, but Elena only has yesterday’s sign-up sheet. “If we prepare too few meals, someone may go without. If we prepare too many, food gets wasted,” she thinks.

**Late Morning:** A donor drops off vegetables, bread, and milk. Elena is grateful, but she notices the milk expires tomorrow. “We should use the items that expire soon first,” she says, setting it aside before it gets mixed in with the rest of the supplies.

**Lunch:** While planning the menu, Elena remembers that several families requested vegetarian meals and one child has a dairy allergy. “A meal count isn’t enough,” she thinks. “We also need to know dietary needs before assigning meals.”

**Afternoon:** Volunteers begin packing meal boxes, but two people accidentally pack meals for the same family. Elena catches it just in time. “Once a family has been assigned a meal box, it should be marked clearly,” she says.

**Evening:** Before closing, Elena reviews what was served, what was wasted, and what ingredients remain. “Tomorrow would be easier if I knew how many meals to prepare, which ingredients are close to expiring, and which families still need support,” she thinks.

# Business Requirement

Create software for a community kitchen that determines how many meals to prepare, keeps track of ingredient expiration dates, logs allergies/dietary needs of families, and assigns meals to families.

# Use Cases, Functional & Non-Functional Requirements

* UC1: Volunteer can view information about unassigned families
  * [FR1](https://github.com/maxgbesong/CS690-FinalProject/issues/1): Select from list of families that have not been assigned a meal today
  * [FR2](https://github.com/maxgbesong/CS690-FinalProject/issues/2): Display number of family members, names, and any dietary restrictions
* UC2: Volunteer can assign meals to families
  * [FR3](https://github.com/maxgbesong/CS690-FinalProject/issues/3): Confirm that the correct number of meals have been provided and dietary restrictions are observed
  * [FR4](https://github.com/maxgbesong/CS690-FinalProject/issues/4): Mark the family as having been assigned a meal
  * [NFR1](https://github.com/maxgbesong/CS690-FinalProject/issues/12): (Safety) Dietary restrictions must be easily observed
* UC3: Manager can determine how many meals to prepare
  * [FR5](https://github.com/maxgbesong/CS690-FinalProject/issues/5): List the total number of meals still needed for the day
  * [FR6](https://github.com/maxgbesong/CS690-FinalProject/issues/6): Provide breakdown of meal types
* UC4: Manager can keep track of ingredients and their expiration dates
  * [FR7](https://github.com/maxgbesong/CS690-FinalProject/issues/7): Add ingredients
  * [FR8](https://github.com/maxgbesong/CS690-FinalProject/issues/8): Remove ingredients
  * [FR9](https://github.com/maxgbesong/CS690-FinalProject/issues/9): View list of ingredients sorted by expiration date (soonest first)
* UC5: Manager can keep track of families
  * [FR10](https://github.com/maxgbesong/CS690-FinalProject/issues/10): Add families
  * [FR11](https://github.com/maxgbesong/CS690-FinalProject/issues/11): Remove families

# Constraints

* UI must be console-based
* Use of .NET version 10

# Prototype

<img width="802" height="498" alt="image" src="https://github.com/user-attachments/assets/4edb9c48-0280-4b99-8178-676f7db20398" />

# Prioritization

**High Priority:** _UC3 (FR5-6), UC5 (FR10-11), NFR1_

Most aspects of this software depends on families being part of this system, so being able to add and remove families (UC5) is essential. Aside from this, the most important function of this software is to make sure there are enough meals for all the families, including ones with the right dietary restrictions (UC3 and NFR1).

**Medium Priority:** _UC1 (FR1-2), UC2 (FR3-4)_

The controls for the volunteers (UC1 and UC2) are the next most important functions of the software, as they would not work without the families already in the system, but they are still useful for tracking how many meals are still needed to be prepared and give the volunteers important information on which families should receive what types of meals.

**Low Priority:** _UC4 (FR7-9)_

Tracking the ingredients (UC4) can be the last functionality of the software to be implemented, as it does not need to be as intertwined with the others. Keeping track of ingredients the kitchen has and what will expire soon is important for running the kitchen, but not as immediately important as making sure every family is fed with the appropriate types of meals.