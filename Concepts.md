## Experiences

The main experiences of the app (to begin with) are as follows.

### Menu

Each menu presents as a vertically scrolling (when necessary) stack of buttons. The navigation of the app is very flat in general; it should never take more than 2 button presses to start learning content. In the main menu, the buttons ask the user to switch between the broad category of how they want to view content (the categories below), at the second level, buttons have a progress indicator, showing the user how much progress they've made in that particular sub-category thus far.

### Browser

Within the Browser the user can navigate through all the learnable content, as well as some custom formatted text. This will basically be presented as a kind of Master-Detail, with some custom filtering provided, and a slight change from the usual SplitView style - in order to better accommodate the overall navigation architecture of this specific app. Put simply, there is a collapsible (via swiping) pane to the left that contains a table of all the browsable entities. The main content is presented in a vertically scrolling view with simple markdown formatting, links (HTML and within the Browser), and images. In Compact width, the Master covers the Detail when expanded and is dismissed on selecting an item. In Regular width, the Master shrinks the width of the Detail.

### Flashcards

The user is presented with a number (10 at a time? configurable in preferences?) of cards sequentially. Each card is coloured to indicate what the user is being asked to remember. The user can flip the card to reveal the answer by tapping it (and can flip back and forward any number of times). The user can swipe the card along the four axes to signal how easy they find this card (up = very easy, right = medium easy, down = medium hard, left = very hard). This progresses the user to the next card. When the user swipes the card, it animates off to be replaced by the next card, and an emoticon appears briefly on the edge where they swiped to, to show them the answer they gave. To make this more obvious to the user, particularly on first play, the user can also drag the card. The closer they move to one edge, the more opaque that edge's emoticon becomes. If they let go, the app will need to decide whether it counts as a swipe or not, and either snap it back to central or animate it off. Flashcards supports Undo, but not Redo.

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

