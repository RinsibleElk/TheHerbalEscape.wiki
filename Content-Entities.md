The following are concepts that exist as part of the content of the app.

### Level

This is just a number (1-3). Every content element has a level. The user can filter their level globally, via Preferences. Progress will be scoped to the level that the user has selected. All content that is presented to the user in learning Experiences will be filtered such that all parts of the question/card are <=Level, and at least one ==Level.

### Course

This describes a category of knowledge that is under test.

    /// A Course is a module that can be tested in the app.
    class Course: Codable {
        /// Each Course has a predefined named colour that is used as a visual cue throughout the app.
        var Color: String
        
        /// The name of the course. Used in navigation.
        var Name: String
        
        /// The level of the Course. Used to determine if the Course is applicable for testing based on the user's preferences.
        var Level: Int
    }

### Relationship

This describes a relationship from one content entity to another.

Each relationship has a Course that knowledge of the relationship is in.

### Browsable

This describes an entity that can be viewed in the Browser Experience.

### Question

This describes how to present a relationship within a flashcard or test (the same question is used in both experiences, but with a different style of progression and user interaction).

A variable replacement on $1 is permitted, which the app interprets to define questions on a specific piece of content.

Here is an example of a question defined in JSON:

    {
      "Name": "PlantHerbalFamily",
      "RelationshipType": "ManyToOne",
      "Course": "Plants",
      "BaseContentType": "Plant",
      "TargetContentType": "HerbalFamily",
      "BaseFieldName": "CommonName",
      "TargetFieldName": "HerbalFamily",
      "FlashcardQuestionImageFieldName": "ImageName",
      "ReverseTestAnswerImageFieldName": "ImageName",
      "FlashcardQuestion": "Herbal Family?",
      "TestQuestion": "What is the herbal family of $1?",
      "ReverseTestQuestion": "Which of these plants are in the herbal family $1?"
    }

