# Responding to Changes

##JPSFetchedResultsCollection

###Relationships

**Inherits From**&nbsp;&nbsp;&nbsp;&nbsp;NSObject

**Conforms To**&nbsp;&nbsp;&nbsp;&nbsp;NSMutableCopying

--

###Methods

####collectionWillChangeContent(_:)

Notifies the receiver that the fetched results collection is about to start processing of one or more changes due to an add, remove, move, or update.

####Declaration
```swift
optional func collectionWillChangeContent(_ collection: JPSFetchedResultsCollection)
```

####Parameters
#####controller
&nbsp;&nbsp;&nbsp;&nbsp;The fetched results controller that sent the message.

<br />

####collectionDidChangeContent(_:)

Notifies the receiver that the fetched results controller has completed processing of one or more changes due to an add, remove, move, or update.

####Declaration
```swift
optional func collectionDidChangeContent(_ collection: JPSFetchedResultsCollection)
```

####Parameters
#####controller
&nbsp;&nbsp;&nbsp;&nbsp;The fetched results controller that sent the message.

<br />

####collection(_:didChange:atSectionIndex:for:)

Notifies the receiver of the addition or removal of a section.

####Declaration
```swift
optional func collection(_ container: JPSFetchedResultsCollection, didChange section: NSFetchedResultsSectionInfo, atSectionIndex sectionIndex: Int, for type: NSFetchedResultsChangeType)
```

####Parameters
#####controller
&nbsp;&nbsp;&nbsp;&nbsp;The fetched results controller that sent the message.
#####section
&nbsp;&nbsp;&nbsp;&nbsp;The section that changed.
#####sectionIndex
&nbsp;&nbsp;&nbsp;&nbsp;The index of the changed section.
#####type
&nbsp;&nbsp;&nbsp;&nbsp;The type of change (insert or delete). Valid values are insert and delete.

<br />

####collection(_:didChange:at:for:newIndexPath:)

Notifies the receiver that a fetched object has been changed due to an add, remove, move, or update.

####Declaration
```swift
optional func collection(_ collection: JPSFetchedResultsCollection, didChange anObject: Any, at indexPath: IndexPath?, for type: NSFetchedResultsChangeType, newIndexPath: IndexPath?)
```

####Parameters
#####controller
&nbsp;&nbsp;&nbsp;&nbsp;The fetched results controller that sent the message.
#####anObject
&nbsp;&nbsp;&nbsp;&nbsp;The object in controller’s fetched results that changed.
#####indexPath
&nbsp;&nbsp;&nbsp;&nbsp;The index path of the changed object (this value is nil for insertions).
#####type
&nbsp;&nbsp;&nbsp;&nbsp;The type of change. For valid values see NSFetchedResultsChangeType.
#####newIndexPath
&nbsp;&nbsp;&nbsp;&nbsp;The destination path for the object for insertions or moves (this value is nil for a deletion).