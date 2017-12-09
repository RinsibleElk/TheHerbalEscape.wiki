## Experiences



## Content Entities

The following are concepts that exist as part of the content of the app.

### Level

This is just a number (1-3). Every content element has a level. The user can filter their level globally, via Preferences. Progress will be scoped to the level that the user has selected. All content that is presented to the user in learning Experiences will be filtered such that all parts of the question/card are <=Level, and at least one ==Level.

### Testable

This describes a category of knowledge that is under test.

### Relationship

This describes a relationship from one content entity to another.

### Browsable

This describes an entity that can be viewed in the Browser Experience.

### Question

This describes how to present a relationship within a flashcard or test (the same question is used in both experiences, but with a different style of progression and user interaction).

## Progress Entities

The following are concepts that exist as part of progress tracking within the app. CoreData is used (with iCloud - if the user wants???) to persist user progress from one session to the next.

### Progressable

The basic unit of progress, this is keyed by:
- Relationship
- The name of the BaseEntity of that Relationship

The information stored is:
- The next date that this should be due to be shown to the user
- How easy the user found it last time
- How many times the user has indicated consecutively that they found it Very Easy.

