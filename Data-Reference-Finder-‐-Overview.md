The Data Reference finder is a feature of the GameCodersToolkit visual studio extension.  
It allows to find reference to code defined data identifiers in data files on disk.  
Data files are supported in XML format which can be parsed based on a user defined configuration to extract Data Entries from your data files.  

# Features

## Data Reference Finding

This is the main feature of this Module. You can search for references to Data Entries you created in Code.  
See [Data Reference Finder - Configuration](https://github.com/S0nix12/GameCodersToolkitExtension/wiki/Data-Reference-Finder-%E2%80%90-Configuration) to get an overview how to configure this Module to properly find references in your Data.  
You can either use a very basic search by text in your data files.  
If you setup proper ParsingDescriptions though you get the full power of the reference finder and can find references given more context aware results.   

### Examples
Given this line of code which represents a guid identifier.  
`static const char* THIS_IS_AN_EVENT_GUID = "fa3d58ef-6547-47ee-a021-1258fe9c07e4"`

Placing your caret anywhere on this line you can execute the command in Visual Studio _DataReferenceFinder.FindReferencesInDatabase_.  
This will list your results in the Data Reference Results window.

## Data Reference Results Window
This Tool Window allows you to view the last reference search operations and their results.  
You can use the Filter text field to search your results by string.  
![DataReferenceResults](https://github.com/user-attachments/assets/3a1656d0-a6b9-4783-af4e-779c6d387817)

## Data Explorer
You can view all parsed Data Entries in the Data Explorer window.  
Based on your configuration you can filter the view by Data Types. Also you can use the search text field to filter by text.  
You can also search for references of one Data Entry in other Data Entries in your parsed data.  
![DataExplorer](https://github.com/user-attachments/assets/f81981c9-cd32-4296-abe0-3f57698743b5)  
![DataExplorer_ContextMenu](https://github.com/user-attachments/assets/f1963667-2947-49af-9b32-7f9145dfc4c1)  

## Data Editor Connection
You can setup a Websocket connection with your Data Editor. Which allows to directly open found data in your editor.  
Support on the Data Editor side to connect to the Websocket and react to the send message needs to be implemented by you.  
![OpenInDataEditor](https://github.com/user-attachments/assets/90cca2e3-26de-4281-be50-e9e7966cf625)

## Code Lens
The extension adds Code Lens display for Guid based data identifiers. When a Guid is found in your Code you will automatically get a display of how many references there are to this Guid in your parsed data.  
You can also open the entry and see exactly where those references are.  
![CodeLens](https://github.com/user-attachments/assets/50561877-60ab-477f-b814-0be1b70dad26)




