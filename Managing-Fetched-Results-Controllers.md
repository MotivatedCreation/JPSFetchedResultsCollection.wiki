# Managing Fetched Results Controllers

##JPSFetchedResultsCollection

###Relationships

**Inherits From**&nbsp;&nbsp;&nbsp;&nbsp;NSObject

**Conforms To**&nbsp;&nbsp;&nbsp;&nbsp;NSMutableCopying

--

###Methods

####performFetch()

Executes the receiver's fetch request.

####Declaration
```swift
func performFetch() throws
```

####Parameters

#####error
&nbsp;&nbsp;&nbsp;&nbsp;If the fetch is not successful, upon return contains an error object that describes the problem.

####Return Value

true if the fetch executed successfully, otherwise false.

<br />

####fetchedResultsController(for:)

Finds the fetched results controller containing the specified section.

####Declaration
```swift
func fetchedResultsController(for sectionIndex: Int) -> NSFetchedResultsController<NSFetchRequestResult>?
```

####Parameters

#####sectionIndex
&nbsp;&nbsp;&nbsp;&nbsp;The index of the section.

####Return Value

The fetched results controller containing the specified section, if it exists.

<br />

####fetchedResultsController(for:)

Finds the fetched results controller containing the specified section.

####Declaration
```swift
func fetchedResultsController(for sectionIndex: Int) -> NSFetchedResultsController<NSFetchRequestResult>?
```

####Parameters

#####sectionIndex
&nbsp;&nbsp;&nbsp;&nbsp;The index of the section.

####Return Value

The fetched results controller containing the specified section, if it exists.