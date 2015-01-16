## Augment Caching (Augment.Caching.dll)

The Augment.Caching library is a wrapper for two cache providers:
HttpruntimeCahe and MemoryCache. Its concept is simple: *Provide
a simple cache management strategy for use during TDD.* With that
said it has a simple API and much of the management is handled
through the key generator. By convention the cache-key is in the 
format of `Namespace.BaseObject;filters,filters...;IEnumerable'1`,
where the BaseObject is derived from the type being cached. If the
type being cached is a collections of sort (ie. list, dictionary,
or array) the cache-key BaseObject will be derived from the
Generic Arguments used in its construction.

To add an item to the cache provider, call `Cache<T>` on the
CacheManager. If the item exists in the cache, the cached item
is returned otherwise the `loader()` is called and the results
are cached. To differentiate items of the same type in a cache
use the CachManager's `By` method to create a comma delimited
list used by the cache-key.
```
var x = CacheManger.Cache<T>(() => GetT())
		.DurationOf(20.Minutes(), CacheExpiration.Absolute|Sliding, CachePriority)
		.CachedObject;
        // cache-key typeof(T).Fullname;;

var x = CacheManger.Cache<T>(() => GetT())
        .By(filter, filter...)
		.DurationOf(20.Minutes(), CacheExpiration.Absolute|Sliding, CachePriority)
		.CachedObject;
        // cache-key typeof(T).Fullname;filter,filter...;

var x = CacheManger.Cache<IList<T>>(() => GetListOfT())
		.DurationOf(20.Minutes(), CacheExpiration.Absolute|Sliding, CachePriority)
		.CachedObject;
        // cache-key typeof(T).Fullname;;Enumerable`1

var x = CacheManger.Cache<IList<T>>(() => GetListOfT())
        .By(filter, filter...)
		.DurationOf(20.Minutes(), CacheExpiration.Absolute|Sliding, CachePriority)
		.CachedObject;
        // cache-key typeof(T).Fullname;filter,filter...;Enumerable`1
```

To find an existing item in the cache call the CacheManger's
`Find<T>()` method. If the item is not found in the cache null
is returned.
```
var x = CacheManger.Find<T>()
        .By(filter, filter...)
		.CachedObject;

var x = CacheManger.Find<IList<T>>()
        .By(filter, filter...)
		.CachedObject;
```

To remove a single item from the cache use the CacheManager's `Remove()`
method. The `Remove` method will remove the single item found from the
Cache and return it. If an item is not found null is returned.
```
var x = CacheManger.Find<T>()
        .By(filter, filter...)
		.Remove();

var x = CacheManger.Find<IList<T>>()
        .By(filter, filter...)
		.Remove();
```

There is a final method avaiable for removing cached items: `RemoveAll()`.
This method uses a `Regex` expression to find and match against all
keys in the cache. Keep in mind when using `RemoveAll`, using a BaseType
is less restrictive and will remove both BaseType items as well as
IEnumerable ones.
```
CacheManger.Find<UserRole>()
        .By(42, "*")
		.RemoveAll();
		//  matches all keys using the following expression
		//  ^Namespace\.UserRole;42,.*;.*$

CacheManger.Find<IList<UserRole>>()
        .By(42, "*")
		.RemoveAll();
		//  matches all keys using the following expression
		//  ^Namespace\.UserRole;42,.*;IEnumerable`1$
```
