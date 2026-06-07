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
    * NFR1: (Usability) Families will be listed in alphabetical order so volunteers can easily and quickly find them
  * [FR2](https://github.com/maxgbesong/CS690-FinalProject/issues/2): Display number of family members, names, and any dietary restrictions
    * NFR2: (Safety) The dietary restrictions of family members are easily available for volunteers to view
* UC2: Volunteer can assign meals to families
  * [FR3](https://github.com/maxgbesong/CS690-FinalProject/issues/3): Confirm that the correct number of meals have been provided and dietary restrictions are observed
    * NFR3: (Safety) The volunteer must confirm dietary restrictions are met before assigning the meals
  * [FR4](https://github.com/maxgbesong/CS690-FinalProject/issues/4): Mark the family as having been assigned a meal
    * NFR4: (Usability) The volunteer will be able to quickly assign meals to prevent long lines from forming
* UC3: Manager can determine how many meals to prepare
  * [FR5](https://github.com/maxgbesong/CS690-FinalProject/issues/5): List the total number of meals still needed for the day
    * NFR5: (Usability) The system will quickly calculate how many meals are needed so the manager can dedicate more time to other matters
  * [FR6](https://github.com/maxgbesong/CS690-FinalProject/issues/6): Provide breakdown of meal types
    * NFR6: (Safety) The breakdown will ensure the manager knows what dietary restrictions must be observed and in what quantity while planning which meals to make
* UC4: Manager can keep track of ingredients
  * [FR7](https://github.com/maxgbesong/CS690-FinalProject/issues/7): Add ingredients
    * NFR7: (Scalability) The system must be able to keep track of many ingredients in the event of a large donation
  * [FR8](https://github.com/maxgbesong/CS690-FinalProject/issues/8): Remove ingredients
    * NFR8: (Integrity) The system will only remove selected ingredients so no ingredients accidentally go unused
  * [FR9](https://github.com/maxgbesong/CS690-FinalProject/issues/9): View list of ingredients
    * NFR9: (Usability) The list of ingredients will be easy to read so the manager can quickly pick out which ingredients must be used before they expire
* UC5: Manager can keep track of families
  * [FR10](https://github.com/maxgbesong/CS690-FinalProject/issues/10): Add families
    * NFR10: (Integrity) A file that keeps track of families, family members, and dietary restrictions will be updated each time a family is added
  * [FR11](https://github.com/maxgbesong/CS690-FinalProject/issues/11): Remove families
    * NFR11: (Integrity) The system will only remove selected families so that no one accidentally goes hungry or has to wait long for a meal due to software issues

# Constraints

* UI must be console-based
* Use of .NET version 10

# Prototype

<img width="802" height="498" alt="image" src="https://github.com/user-attachments/assets/4edb9c48-0280-4b99-8178-676f7db20398" />

# Prioritization

**High Priority:** _UC3 (FR & NFR 5-6) and UC5 (FR & NFR 10-11)_

Most aspects of this software depends on families being part of this system, so being able to add and remove families (UC5) is essential. Aside from this, the most important function of this software is to make sure there are enough meals for all the families, including ones with the right dietary restrictions (UC3).

**Medium Priority:** _UC1 (FR & NFR 1-2) and UC2 (FR & NFR 3-4)_

The controls for the volunteers (UC1 and UC2) are the next most important functions of the software, as they would not work without the families already in the system, but they are still useful for tracking how many meals are still needed to be prepared and give the volunteers important information on which families should receive what types of meals.

**Low Priority:** _UC4 (FR & NFR 7-9)_

Tracking the ingredients (UC4) can be the last functionality of the software to be implemented, as it does not need to be as intertwined with the others. Keeping track of ingredients the kitchen has and what will expire soon is important for running the kitchen, but not as immediately important as making sure every family is fed with the appropriate types of meals.