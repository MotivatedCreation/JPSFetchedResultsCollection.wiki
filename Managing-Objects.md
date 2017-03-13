# Managing Collection Items

##JPSFetchedResultsCollection

###Relationships

**Inherits From**&nbsp;&nbsp;&nbsp;&nbsp;NSObject

**Conforms To**&nbsp;&nbsp;&nbsp;&nbsp;NSMutableCopying

--

###Methods

####indexPath(for:)

Retrieves the index path for the specified object.

####Declaration
```swift
func indexPath(for object: NSManagedObject) -> IndexPath?
```

####Parameters
#####object
&nbsp;&nbsp;&nbsp;&nbsp;The object.

####Return Value

The index path of the specified object.

<br />

####object(at:)

Retrieves the object at the specified index path.

####Declaration
```swift
func object(at indexPath: IndexPath) -> AnyObject
```

####Parameters
#####object
&nbsp;&nbsp;&nbsp;&nbsp;The object.

####Return Value

The object at the specified index path.