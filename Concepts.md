## Experiences


### Tests

To begin with, we'll do multiple choice only. The user is presented with a question in a coloured card, four answer buttons and one Continue button. The question will indicate whether there can be multiple answers or not.
- Multiple answers: The user selects as many as they want by tapping and untapping the cards. The Continue button is only pressable if one or more is selected.
- Single answer: The user selects a card. If they select another, then it switches. The Continue button is only pressable after an answer is selected.
After the user presses Continue, the correct answer and mistakes are revealed, by highlighting the cards, a score is incremented, and the user presses Continue again to proceed to the next question.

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

