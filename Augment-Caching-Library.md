## Augment Caching (Augment.Caching.dll)

The Augment.Caching library is a wrapper to two cache providers:
HttpruntimeCahe and MemoryCache. Its concept is simple: *Provide
a simple cache management strategy that can be part of a TDD.*
With that said many things in the development world that are made
simple are by convention, thus Augment.Caching is implemented 
whereby each cache-key is auto-magic to create relationships
between objects (more on that later as we move through some 
examples).

#### Storing, Retrieving, and Removing a list of User objects

```
IList<User> users = CacheManager.Cache(() => GetUsers()).CachedObject;

IList<User> sameList = CacheManager.Find<IList<User>>().CachedObject;

IList<User> stillSame = CacheManager.Find<IList<User>>().Remove();
```

It should be noted that ALL arrays/lists/collections/dictionaries are stored
with the same root key: `Namespace.Object;Enumerable;`.  If you have
to differentiate each cached type list of users, use the `By` method:
```
IList<User> users = CacheManager.Cache(() => GetUsersList()).By("list").CachedObject;
// cache key = Namespace.User;Enumerable;list;

IDictionary<int, User> userLookup = CacheManager.Cache(() => GetUsersLookup()).By("dict").CachedObject;
// cache key = Namespace.User;Enumerable;dict;

User[] arrayUsers = CacheManager.Cache(() => GetUsersArray()).By("array").CachedObject;
// cache key = Namespace.User;Enumerable;array;

User[] arrayUsers = CacheManager.Cache(() => GetUsersWith("%S%")).By("%S%").CachedObject;
// cache key = Namespace.Object;Enumerable;%S%;

User[] arrayUsers = CacheManager.Cache(() => GetUsersWith("%S%")).By("array").By("%S%").CachedObject;
// cache key = Namespace.User;Enumerable;array;%S%;

User[] arrayUsers = CacheManager.Cache(() => GetUsersWith("%T%")).By("array").By("%T%").CachedObject;
// cache key = Namespace.User;Enumerable;array;%T%;
```

Removing multiple items from a cache is simple, once you get the cache-key
concept.  To remove multiple items from the cache simply:
```
// to remove all arrays that were stored with the "array" context
CacheManager.Find<User[]>().By("array").RemoveAll();

// is the same as
CacheManager.Find<IList<User>>().By("array").RemoveAll();

// to remove a single list item (make sure you use the "By" method)
CacheManager.Find<IList<User>>().By("array").By("%S%").RemoveAll();
```

#### Storing, Retrieving, and Removing a single of User object

```
int id = 42;

User user = CacheManager.Cache(() => GetUser(id)).By(id).CachedObject;
// cache key = Namespace.User;42;

// for a composite primary key the following is recommended
string rid = "ADMIN";

UserRole ur = CacheManager.Cache(() => GetUserRole(id, rid)).By(id, rid).CacheObject;
// cache key = Namespace.UserRole;42,ADMIN;
```

The removal of the above entries can be are both easy and useful. Again provided you're
following the cache-key convention that is created.
```
// remove a single user
CacheManager.Find<User>().By(42).Remove();

// remove EVERYTHING User related object in the cache,
// this includes lists too
CacheManager.Find<User>().RemoveAll();

// remove ALL user roles for the current user
CacheManager.Find<UserRole>().By(42, "*").RemoveAll();
// cache-key Namespace.UserRole;42,*;

```

For the UserRole RemoveAll example above, a regex pattern is
created `^Namespace.UserRole;42,[^;]*;` such that we can match
the beginning of each cache-key and remove appropriately.





---
In the above example, if there's a cache miss then the loader function
`GetUsers()` is called and cached with a default absolute duration
of 20 minutes, and a normal cache priority.

Grabbing a list is great, but let's say you need to store and retrieve
a single User object.  That's simple too:
```
User user = CacheManager.Cache(() => GetUser(123)).By(123).CachedObject;

User sameUser = CacheManager.Find<User>().By(123).CacheObject;
```

