## EventsCollectionCreator is an editor extension, which allows you to create event collection preset. 

Find this tool in "Assets -> Game Calendar Kit -> Event Collection Creator"

Use partial keyword to extend basic class and create your own realization.
```csharp
    public partial class EventsCollectionCreator : EditorWindow
```
### Partial Methods

* CreateNewEvent is method for creating new event. 
 
```csharp
    partial void CreateNewEvent();
```
* ShowPrefeences is method to draw Object fields, collection name, and button "Create new collection".
```csharp
    partial void ShowPrefeences();
```
* ShowCalendar is method to draw calendar and controlls to set info to new event.
```csharp
    partial void ShowCalendar();
```
* ShowEvents is method to show all created event and possibility to delete it.
```csharp
    partial void ShowEvents();
```

