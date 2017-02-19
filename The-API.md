The API is built using Laravel and restful principals. Check the [Laravel Documentation](https://laravel.com/docs/master/controllers#resource-controllers) to find out how they are implemented. 

# JSON Structure

When you get a response from the server on a route it will look like this:
```
{
   'id:1,                    // The unique database key (integer) all records have these even if they're not returned
   'slug:'bob_stevens',      // The unique slug we recommend using to access records stored in the database
   'first_name':'Bob',       // A normal variable in the database (snake case)
   'last_name':'Stevens',    // A normal variable in the database (snake case)
   '_name':"Bob Stevens",    // A generated read only value (starting with _ underscore) you can't set these directly
   'comments':{              // A related table
      'id':'1',  
      'text':'Woah',         // Comment text 
      '_rank':22             // A generated read only value (starting with _ underscore)
   },
   '_voteDates':{            // A generated read only value. It might look like a relation and have to do with a relation but it's not.
      '2018-2-1','2019-3-1'  
   }
  }
}
```

# Routes

In the command line you can see the available routes by running the line:
```
php artisan route:list
```

### User and Motions

`/api/resource/ INDEX (get)`
Will return an index of the resource, query filters will make sure the default view is what you can actually see

`/api/resource/store STORE (post)`
Does the initial store of a resource, returns the resource on success or will have an error if validation or permission failed

`/api/resource/X SHOW (get)`
Will fetch this resource, if you are logged in it will get all the data you have permission for on this resource (to populate the edit form/review as well)

`/api/resource/X UPDATE (patch)`
Does the store of the resource, takes updates with even just one field each time.

`/api/resource/X DESTROY (delete)`
Deletes the record, sometimes soft deletes or setting it to a neutral position

### Votes/Comments/Comment Votes

These are dependent on other resources to exist so the are set to work with 

`/api/resource/ INDEX (get)`
Will return an index of the resource

`/api/parentresource/resource STORE (post)`
Does the initial store of a resource tied to the (required) parent resource, returns the resource on success or will have an error if validation or permission failed

`/api/parentresource/resource INDEX (get)`
Will return an index of the resource related to the parent resource. So the comments of a motion, or the comments of a user.

`/api/resource/X SHOW (get)`
Will fetch this resource, if you are logged in it will get all the data you have permission for on this resource (to populate the edit form/review)

`/api/resource/X/ UPDATE (patch)`
Does the store of the resource, takes updates with even just one field each time.

`/api/resource/X DESTROY (delete)`
Deletes the record, sometimes soft deletes but if you run it twice it will delete it as far as it is able to
