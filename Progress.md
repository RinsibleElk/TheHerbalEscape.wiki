We store in CoreData the following information:

- question name (key)
- content name (key)
- lastDifficulty (easy/hard/veryEasy/veryHard)
- numEasy (how many times the user has found this very easy in a row)
- dueDate (when this is next due to be tested - we use a Leitner-style system to decay this so that users should be tested on things they know well less frequently than things they know less well)
