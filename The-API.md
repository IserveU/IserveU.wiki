## User and Motions

`/api/resource/ INDEX (get)`
Will return an index of the resource, query filters will make sure the default view is what you can actually see

`/api/resource/store STORE (post)`
Does the initial store of a resource, returns the resource on success or will have an error if validation or permission failed

`/api/resource/X SHOW (get)`
Will fetch this resource, if you are logged in it will get all the data you have permission for on this resource (to populate the edit form/review as well)

`/api/resource/X/ UPDATE (update)`
Does the store of the resource, takes updates with even just one field each time.

`/api/resource/X DESTROY (delete)`
Deletes the record, sometimes soft deletes or setting it to a neutral position

## Votes/Comments/Comment Votes

These are dependent on other resources to exist so the are set to work with 

`/api/resource/ INDEX (get)`
Will return an index of the resource

`/api/parentresource/resource STORE (post)`
Does the initial store of a resource tied to the (required) parent resource, returns the resource on success or will have an error if validation or permission failed

`/api/parentresource/resource INDEX (get)`
Will return an index of the resource related to the parent resource, if you are logged in it will return an index that applies to you (your comments, your votes, motions with your votes)

`/api/resource/X SHOW (get)`
Will fetch this resource, if you are logged in it will get all the data you have permission for on this resource (to populate the edit form/review)

`/api/resource/X/ UPDATE (update)`
Does the store of the resource, takes updates with even just one field each time.

`/api/resource/X DESTROY (delete)`
Deletes the record, sometimes soft deletes but if you run it twice it will delete it as far as it is able to
