`/api/resource/ INDEX (get)`
Will return an index of the resource, if you are logged in it will return an indext that applies to you (your comments, your votes, motions with your votes)

`/api/resource/create CREATE (get)`
Will check you can create a resource and returns the fields that you can submit in a store method, pointing out the value types expected and if they are required

`/api/resource/store STORE (post)`
Does the initial store of a resource, returns the resource on success or will have an error if validation or permission failed

`/api/resource/X SHOW (get)`
Will fetch this resource, if you are logged in it will get all the data you have permission for on this resouce (to populate the edit form/review)

`/api/resource/X/edit EDIT (get)`
Will check you can edit this particular resource and returns the fields that you can submit in the update method, pointing out the value types expected, if they are required and if they are locked (locked fields can't be changed once being set)

`/api/resource/X/ UPDATE (update)`
Does the store of the resource, takes updates with even just one field each time.

`/api/resource/X DESTROY (delete)`
Deletes the record, sometimes soft deletes but if you run it twice it will delete it as far as it is able to