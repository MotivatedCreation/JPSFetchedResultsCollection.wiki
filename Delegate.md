### Delegate
Assign a delegate to monitor changes to the **JPSFetchedResultsContainer**. Thus, allowing you to change your view accordingly.
```
func containerWillChangeContent(container: JPSFetchedResultsContainer)

func containerDidChangeContent(container: JPSFetchedResultsContainer)

func container(container: JPSFetchedResultsContainer, didChangeSection sectionInfo: NSFetchedResultsSectionInfo, atIndex sectionIndex: Int, forChangeType type: NSFetchedResultsChangeType)

func container(container: JPSFetchedResultsContainer, didChangeObject anObject: AnyObject, atIndexPath indexPath: NSIndexPath?, forChangeType type: NSFetchedResultsChangeType, newIndexPath: NSIndexPath?)
```