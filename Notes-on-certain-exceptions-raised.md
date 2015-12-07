### Exceptions running TFS Cruiser

The below exceptions no longer apply as TFS Cruiser now uses the REST API.

**_Exception: Could not load file or assembly 'Microsoft.TeamFoundation.WorkItemTracking.Client.DataStoreLoader' or one of its dependencies. An attempt was made to load a program with an incorrect format._**

This error results from not having the AppPool TFS Cruiser is running in having "Enable 32-bit Applications" set to false in Advanced Settings