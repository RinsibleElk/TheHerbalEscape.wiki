The following are concepts that exist as part of progress tracking within the app. CoreData is used (with iCloud - if the user wants???) to persist user progress from one session to the next.

### Progressable

The basic unit of progress, this is keyed by:
- Relationship
- The name of the BaseEntity of that Relationship

The information stored is:
- The next date that this should be due to be shown to the user
- How easy the user found it last time
- How many times the user has indicated consecutively that they found it Very Easy.
