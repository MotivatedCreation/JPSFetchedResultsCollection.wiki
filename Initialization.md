# Initialization

##JPSFetchedResultsCollection

###Relationships

**Inherits From**&nbsp;&nbsp;&nbsp;&nbsp;NSObject

**Conforms To**&nbsp;&nbsp;&nbsp;&nbsp;NSMutableCopying

--

###Type Properties

####emptyFetchedResultsControllerIndexes
&nbsp;&nbsp;&nbsp;&nbsp;An index set containing the indexes of empty sections.

####Declaration
```swift
var emptyFetchedResultsControllerIndexes: NSIndexSet? { get }
```

<br />

####fetchedResultsControllers
&nbsp;&nbsp;&nbsp;&nbsp;An array containing all of the fetched results controllers.

####Declaration
```swift
var fetchedResultsControllers: [NSFetchedResultsController<NSFetchRequestResult>] { get }
```

<br />

####delegate
&nbsp;&nbsp;&nbsp;&nbsp;The object that is notified whenever the fetched results change.

####Declaration
```swift
weak var delegate: JPSFetchedResultsCollectionDelegate? { get set }
```

<br />

####fetchedObjects
&nbsp;&nbsp;&nbsp;&nbsp;An array containing all of the fetched objects.

####Declaration
```swift
var fetchedObjects: [AnyObject] { get }
```

<br />

####sections
&nbsp;&nbsp;&nbsp;&nbsp;An array containing all of the sections.

####Declaration
```swift
var sections: [NSFetchedResultsSectionInfo] { get }
```

<br />

####fetchRequests
&nbsp;&nbsp;&nbsp;&nbsp;An array containing all of the fetch requests.

####Declaration
```swift
var fetchRequests: [NSFetchRequest<NSFetchRequestResult>] { get }
```

<br />

####managedObjectContexts
&nbsp;&nbsp;&nbsp;&nbsp;An array containing all of the managed object contexts.

####Declaration
```swift
var managedObjectContexts: [NSManagedObjectContext] { get }
```

<br />

####sectionNameKeyPaths
&nbsp;&nbsp;&nbsp;&nbsp;An array containing all of the section name key paths.

####Declaration
```swift
var sectionNameKeyPaths: [String]? { get }
```

<br />

####cacheNames
&nbsp;&nbsp;&nbsp;&nbsp;An array containing all of the cache names.

####Declaration
```swift
var cacheNames: [String]? { get }
```

<br />

####sectionIndexTitles
&nbsp;&nbsp;&nbsp;&nbsp;An array containing all of the section index titles.

####Declaration
```swift
var sectionIndexTitles: [String] { get }
```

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