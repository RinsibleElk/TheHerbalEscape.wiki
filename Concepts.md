This section discusses the main concepts used within the app, both at a user level and at a core architectural level.
- [[Experiences]]
- [[Content Entities]]


### Progressable

The basic unit of progress, this is keyed by:
- Relationship
- The name of the BaseEntity of that Relationship

The information stored is:
- The next date that this should be due to be shown to the user
- How easy the user found it last time
- How many times the user has indicated consecutively that they found it Very Easy.

