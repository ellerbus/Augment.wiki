## Augment Caching (Augment.Caching.dll)

The Augment.Caching library is a wrapper to two cache providers:
HttpruntimeCahe and MemoryCache. Its concept is simple: *Provide
a simple cache management strategy that can be part of a TDD.*
With that said many things in the development world that are made
simple are by convention, thus Augment.Caching is implemented 
whereby each cache-key is auto-magically to create relationships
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
// cache key = Namespace.Object;Enumerable;list;

IDictionary<int, User> userLookup = CacheManager.Cache(() => GetUsersLookup()).By("dict").CachedObject;
// cache key = Namespace.Object;Enumerable;dict;

User[] arrayUsers = CacheManager.Cache(() => GetUsersArray()).By("array").CachedObject;
// cache key = Namespace.Object;Enumerable;array;

User[] arrayUsers = CacheManager.Cache(() => GetUsersWith("%S%")).By("%S%").CachedObject;
// cache key = Namespace.Object;Enumerable;%S%;

User[] arrayUsers = CacheManager.Cache(() => GetUsersWith("%S%")).By("array").By("%S%").CachedObject;
// cache key = Namespace.Object;Enumerable;array;%S%;

User[] arrayUsers = CacheManager.Cache(() => GetUsersWith("%T%")).By("array").By("%T%").CachedObject;
// cache key = Namespace.Object;Enumerable;array;%T%;

// to remove all arrays simply:
CacheManager.Find<IList<User>>().By("array").RemoveAll();
//
CacheManager.Find<IList<User>>().By("array").RemoveAll();
```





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

