### Managing Fetched Results Controllers

#### Obtaining Fetched Results Controllers
```
let aFetchedResultsController = ...
let index = fetchedResultsContainer.indexOfFetchedResultsController(aFetchedResultsController)
```

**OR**

```
let index = 0
let aFetchedResultsController = fetchedResultsContainer.fetchedResultsControllerAtIndex(index)
```

#### Inserting Fetched Results Controllers

```
let index = 0
let aFetchedResultsController = ...
fetchedResultsContainer.insertFetchedResultsControllerAtIndex(aFetchedResultsController, atIndex: index)
```

#### Replacing Fetched Results Controllers
Replace **NSFetchedResultsControllers** when you want to change specific or all sections for an entity.
```
let index = 0
let withFetchedResultsController = ...
fetchedResultsContainer.replaceFetchedResultsControllerAtIndex(index, withFetchedResultsController: withFetchedResultsController)
fetchedResultsContainer.performFetch()
```

**OR**

```
let aFetchedResultsController = ...
let withFetchedResultsController = ...
fetchedResultsContainer.replaceFetchedResultsController(aFetchedResultsController, withFetchedResultsController: withFetchedResultsController)
fetchedResultsContainer.performFetch()
```

#### Removing Fetched Results Controllers
Remove **NSFetchedResultsControllers** when you want to remove specific or all sections for an entity.
```
let aFetchedResultsController = ...
fetchedResultsContainer.removeFetchedResultsController(aFetchedResultsController)
```

**OR**

```
let index = 0
fetchedResultsContainer.removeFetchedResultsControllerAtIndex(index)
```
