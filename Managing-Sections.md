# Managing Sections

##JPSFetchedResultsCollection

###Relationships

**Inherits From**&nbsp;&nbsp;&nbsp;&nbsp;NSObject

**Conforms To**&nbsp;&nbsp;&nbsp;&nbsp;NSMutableCopying

--

###Methods

####numberOfObjects(in:)

####Declaration
```swift
func numberOfObjects(in sectionIndex: Int) -> Int
```

####Parameters
#####sectionIndex
&nbsp;&nbsp;&nbsp;&nbsp;The index of the section.

####Return Value
The number of objects in the specified section.

<br />

####section(forSectionIndexTitle:at:)

####Declaration
```swift
func section(forSectionIndexTitle title: String, at sectionIndex: Int) -> Int
```

####Parameters
#####title
&nbsp;&nbsp;&nbsp;&nbsp;The title of the section index.
#####sectionIndex
&nbsp;&nbsp;&nbsp;&nbsp;The index of the section.

####Return Value
The section index title corresponding to the specified section index.

<br />

####func sectionIndexTitle(forSectionName:)

####Declaration
```swift
func sectionIndexTitle(forSectionName sectionName: String) -> String?
```

####Parameters
#####sectionName
&nbsp;&nbsp;&nbsp;&nbsp;The name of the section.

####Return Value
The section index title corresponding to the specified section name.