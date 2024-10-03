# Data Reference Finder

The **Data Reference Finder** is a powerful tool within the GameCodersToolkit Visual Studio extension. It allows you to locate references to code-defined data identifiers stored in your data files (XML format). By configuring the tool, you can extract and analyze data entries for better context-aware reference searching.

> **Note**: Only XML format data is supported for parsing.

---

# Features

## Data Reference Finding

This is the core feature of the Data Reference Finder. You can search for references to data entries from your code.

1. **Basic Text Search**: Perform a basic text-based search in your data files.
2. **Context-Aware Search**: By setting up parsing descriptions, you unlock advanced search capabilities, giving you precise, context-rich results.

See [Data Reference Finder - Configuration](https://github.com/S0nix12/GameCodersToolkitExtension/wiki/Data-Reference-Finder-%E2%80%90-Configuration) to learn how to configure this feature.

### Examples
Given this line of code which represents a guid identifier.  
`static const char* THIS_IS_AN_EVENT_GUID = "fa3d58ef-6547-47ee-a021-1258fe9c07e4"`

Placing your caret anywhere on this line you can execute the command in Visual Studio _DataReferenceFinder.FindReferencesInDatabase_.  
This will list your results in the Data Reference Results window.

---

## Data Reference Results Window

This window displays the results of your reference search operations. You can use the filter bar to narrow down your results.

- **Filtering**: Type into the search field to filter by strings.
- **Operations**: You can view past search operations and their results for easier management.

![DataReferenceResults](https://github.com/user-attachments/assets/3a1656d0-a6b9-4783-af4e-779c6d387817)

---

## Data Explorer

You can view all parsed Data Entries in the **Data Explorer** window. Based on your configuration, you can filter the view by Data Types. You can also use the search field to filter by specific text.

- **Reference Search**: Search for references of one Data Entry in other entries in your parsed data.

![DataExplorer](https://github.com/user-attachments/assets/f81981c9-cd32-4296-abe0-3f57698743b5)  
![DataExplorer_ContextMenu](https://github.com/user-attachments/assets/f1963667-2947-49af-9b32-7f9145dfc4c1)

---

## Data Editor Connection

You can set up a WebSocket connection with your Data Editor, which allows you to directly open the found data in your editor. 
> **Important:** You must implement the WebSocket connection support on the Data Editor side to make use of this feature.

![OpenInDataEditor](https://github.com/user-attachments/assets/90cca2e3-26de-4281-be50-e9e7966cf625)

---

## Code Lens

The extension adds **Code Lens** display for GUID-based data identifiers. When a GUID is found in your code, the Code Lens will automatically show how many references exist to this GUID in your parsed data. 
* **Reference View:** Clicking on the Code Lens entry will show you the details from where this is referenced

![CodeLens](https://github.com/user-attachments/assets/50561877-60ab-477f-b814-0be1b70dad26)




