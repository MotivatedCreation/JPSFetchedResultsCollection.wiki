### Empty Sections
Create empty sections by adding a **JPSEmptyFetchedResultsController** to the array passed in to the constructor. **JPSEmptyFetchedResultsController** contains a custom object called **JPSEmptyFetchedResultsSectionInfo** that conforms to **NSFetchedResultsSectionInfo**. This way you can give the empty section a name, indexTitle, etc.
```
let emptyFetchedResultsController = JPSEmptyFetchedResultsController()
emptyFetchedResultsController.emptySection.name = "Empty Section"
emptyFetchedResultsController.emptySection.indexTitle = "Empty Index Title"
```