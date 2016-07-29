### Managing Objects

#### Fetching Objects
Fetch objects from Core Data the same way as a **NSFetchedResultsController**.
```
fetchedResultsContainer.performFetch()
```

#### Obtaining Objects
Obtain objects from a section the same way as a **NSFetchedResultsController**.
```
let indexPath = NSIndexPath(...)
fetchedResultsContainer.objectAtIndexPath(indexPath)
```

**OR**

```
let managedObject = ...
fetchedResultsContainer.indexPathForObject(managedObject)
```

#### Obtaining Number of Objects per Section
```
let section = 0
fetchedResultsContainer.numberOfObjectsInSection(section)
```

**OR**

```
let section = 0
fetchedResultsContainer.sections[section].numberOfObjects
```