# Domain Model

<img width="598" height="504" alt="image" src="https://github.com/user-attachments/assets/33dd3c2c-c8e0-4196-afb5-3e10283e71ed" />

# Activity Diagrams

## UC1: Volunteer can view information about unassigned families

<img width="489" height="706" alt="image" src="https://github.com/user-attachments/assets/ebd34599-afc4-4d19-a359-0cb6f8fe54d0" />

## UC2: Volunteer can assign meals to families

<img width="467" height="782" alt="image" src="https://github.com/user-attachments/assets/171ad1f5-2f14-4188-8060-d88cd180a3f8" />

## UC3: Manager can determine how many meals to prepare

<img width="164" height="419" alt="image" src="https://github.com/user-attachments/assets/98202375-b431-4d92-8c8d-33ef26ea658a" />

## UC4: Manager can keep track of ingredients and their expiration dates

<img width="553" height="745" alt="image" src="https://github.com/user-attachments/assets/b438b75f-0598-4a5e-a51c-64f966c47a28" />

## UC5: Manager can keep track of families

<img width="535" height="636" alt="image" src="https://github.com/user-attachments/assets/7b09ed1f-4b82-444f-b80c-be2af6c75baf" />

# UI Design

**Select role**
```
Welcome to Elena's Community Kitchen!

Please select your role:

> Volunteer
> Manager
```

**Volunteer menu**
```
Select an option:

> View families
> Assign meals
```

**View families**
```
What would you like to view?

> All families
> Unassigned families
```

**Family list**
```
Select a family:

  ~Family Name~   ~Assigned Meal?~
> Brown           Y
> Davis           N
> Garcia          N
> Miller          Y
> Smith           N
...
```

**Assign meals**
```
Assigning meals for...
Family: Brown

Total meals needed: 6
Gluten-free: 2
Vegetarian: 1
No restrictions: 3

Confirm that all dietary restrictions have been observed before continuing.

> Assign meals
```

**Manager menu**
```
Select an option:

> Track families
> Track ingredients
> Track meals
```

**Manager track families**
```
Select an option:

> View families
> Add family
> Remove family
```

**Add family**
```
Input family name:

Input family member name:

Select [family member name]'s dietary restrictions:

> Lactose Free
> Gluten Free
> Vegetarian
> Nut Free
> Vegan
> Kosher

Add another family member?

> Yes
> No
```

**Remove family**
```
Select a family to remove:

> Brown
> Davis
> Garcia
> Miller
> Smith
...
```

**Track ingredients**
```

```

**View available ingredients**
```

```

**Add ingredient**
```

```

**Remove ingredient**
```

```

**Track meals**
```

```

# Architecture

<img width="202" height="544" alt="image" src="https://github.com/user-attachments/assets/aaba7bb9-d955-42f6-837c-882feb3e8fc0" />