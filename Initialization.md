# Initialization

##JPSFetchedResultsCollection

###Relationships

**Inherits From**&nbsp;&nbsp;&nbsp;&nbsp;NSObject

--

###Initializers

####init(fetchedResultsControllers:emptySectionIndexes:)

Returns a collection initialized using the given arguments.

####Declaration
```swift
required init(fetchedResultsControllers: [NSFetchedResultsController<NSFetchRequestResult>], emptySectionIndexes: NSIndexSet?)
```

####Parameters

#####fetchedResultsControllers
&nbsp;&nbsp;&nbsp;&nbsp;An array of NSFetchedResultsController instances.

#####emptySectionIndexes
&nbsp;&nbsp;&nbsp;&nbsp;An index set containing the indexes of empty sections.

####Return Value

The receiver initialized with the specified fetched results controllers and empty sections index set.

<br />

####init(fetchRequests:emptySectionIndexes:managedObjectContext:)

Returns a collection initialized using the given arguments.

####Declaration
```swift
convenience init(fetchRequests: [NSFetchRequest<NSFetchRequestResult>], emptySectionIndexes: NSIndexSet?, managedObjectContext context: NSManagedObjectContext)
```

####Parameters

#####fetchRequests
&nbsp;&nbsp;&nbsp;&nbsp;An array of NSFetchRequest instances.

#####emptySectionIndexes
&nbsp;&nbsp;&nbsp;&nbsp;An index set containing the indexes of empty sections.

#####context
&nbsp;&nbsp;&nbsp;&nbsp;The managed object context for the fetch requests.

####Return Value

The receiver initialized with the specified fetched results controllers, empty sections index set, and managed object context.

<br />

####collection(fetchedResultsControllers:emptySectionIndexes:)

Returns a collection initialized using the given arguments.

####Declaration
```swift
class func collection(fetchedResultsControllers: [NSFetchedResultsController<NSFetchRequestResult>], emptySectionIndexes: NSIndexSet?) -> JPSFetchedResultsCollection
```

####Parameters

#####fetchedResultsControllers
&nbsp;&nbsp;&nbsp;&nbsp;An array of NSFetchedResultsController instances.

#####emptySectionIndexes
&nbsp;&nbsp;&nbsp;&nbsp;An index set containing the indexes of empty sections.

####Return Value

The receiver initialized with the specified fetched results controllers and empty sections index set.

<br />

####collection(fetchRequests:emptySectionIndexes:managedObjectContext:)

Returns a collection initialized using the given arguments.

####Declaration
```swift
class func collection(fetchRequests: [NSFetchRequest<NSFetchRequestResult>], emptySectionIndexes: NSIndexSet?, managedObjectContext context: NSManagedObjectContext) -> JPSFetchedResultsCollection
```

####Parameters

#####fetchRequests
&nbsp;&nbsp;&nbsp;&nbsp;An array of NSFetchRequest instances.

#####emptySectionIndexes
&nbsp;&nbsp;&nbsp;&nbsp;An index set containing the indexes of empty sections.

#####context
&nbsp;&nbsp;&nbsp;&nbsp;The managed object context for the fetch requests.

####Return Value

The receiver initialized with the specified fetched results controllers, empty sections index set, and managed object context.