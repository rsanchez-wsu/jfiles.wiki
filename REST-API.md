A REST API would corresponds nicely with how a file browser works.  There are 4 basic operations; create, read, update, and delete (CRUD!!).  Translating that into a REST API should be relatively straight forward. 

I've created a table of API methods and their expected HTTP return values.

| Method         | Collection              | Item                                |
|----------------|-------------------------|-------------------------------------|
| Create         | 201                     | 201, 404 for fail, 409 for conflict |
| Read           | 200 returns list in XML | 200 return XML, 404 if not found    |
| Update/Replace | 404, not valid?         | 200, 204 for NULL, 404 if not found |
| Update/Modify  | 404, not valid?         | 200, 204 for NULL, 404 if not found |
| Delete         | 404, not valid?         | 200, 404 if not found               |

The primary focus right now should be on the read portion of the API.  If we have time later we can begin to work on other parts.  It's important that we blueprint what we want now so that the path forward is clearer.  Regarding the question marked items, I'm not sure if we want to allow updates and deletes on folders.  While you can normally do that in regular file browser, it might be easier to do that from the client side.