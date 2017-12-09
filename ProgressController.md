The ProgressController provides an API to store and fetch Progressables in CoreData.

Errors are thrown on this API to allow the user to decide how to present failures to the user. Often it will be appropriate to simply ignore the error and log it, losing the user's progress, but at least not throwing the user out of the experience or telling the user useless information that they can't really act on.

### Query API

#### fetchProgressables() throws -> [Progressable]


### Store API

#### save() throws

