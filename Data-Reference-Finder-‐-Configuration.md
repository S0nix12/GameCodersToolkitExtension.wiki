To properly work with the Data Reference Finder, you need to create a configuration for it. <br>
The configuration will tell the tool where to find your data and how it can be parsed. (Note only XML data parsing is supported) <br>
The config itself is written in Json format.

# Configuration Parts
## DataLocationEntries
These define a list of locations in which the data for your project is defined. <br>
You can use relative paths (relative to your Solution File) or absolute paths.

### Properties
1. Name - A name to identify your data location entry
2. Path - Path on to your data files. Can be a relative path to your Solution or an absolute path
3. ExtensionFilters - A list of file extensions which are relevant data files. Leaving this empty will include all files. Note that actual parsing of data is only supported for XML files
4. UsedParsingDescriptions - A list of parsing descriptions which are applied to files in this location. Parsing descriptions are defined later in the config

## DataParsingDescriptions
These are one of the core pieces to get the full benefits of the Data Reference finder. The Parsing Descriptions describe which Data to read from your data files and how to convert them to a generic Data Entry format which is used internally by the extension.<br>
For this XML XPath is used to extract the data from XML files.<br>
Data Entries extracted with these descriptions can later be viewed in the Data Explorer and found by what they are referencing.

### Properties
1. Name - Name of the parsing description. Used as parameter for the UsedParsingDescriptions field of Data Location Entries
2. TypeName - Type of Data that is found with this parsing description. If unused the name of the description is also the type
3. BaseExpression - XPath expression which is meant to return an XML node for every entry of this data in a file. All other XPath expressions are evaluated from this node to extract additional data for your data entry
4. EntryIdentifierExpression - XPath expression to extract the identifier of this data entry. The identifier can either be a GUID or a string. You can also combine multiple strings into a single identifier. For this Combine multiple outputs using '|'
5. ReferencedIdentifierExpression - List of XPath expressions to extract identifier of other Data Entries this entry references. To be able to later find references these need to get filled. The extension will later use them as look up when searching for Data Entries referencing a certain identifier
6. ParentIdentifierExpression - XPath expression to extract the identifier of the parent of this data entry. Optional as not every data entry has a parent. Finding proper parents allows to display the extensions proper paths to your data entries when finding references.
7. SubTypeExpression - XPath expression to find a SubType for the specific data entry. All entries found with this parsing description will have the same (Base)Type but can have different SubTypes extracted from XML. (optional)

## GuidFieldIdentifier

List of string values.<br>
If on of those string is found in a word in a code file. This word is recognized as possible guid. The code file is than searched for other occurrences of this word and checks if a guid is in the same line. If that is the case this word is interpreted to be that guid.

## DataEditorServerUri

String value.<br>
Uri to connect to via websocket allowing to send commands to your Data Editor. See: Data Editor Connection (todo: add wiki for that)

# Example Configuration
```
{
  "DataLocationEntries": [
    {
      "Name": "Relative Data Location",
      "Path": "../MyDataFolder/MyDataSubFolder",
      "ExtensionFilters": [
        ".xml"
      ],
      "UsedParsingDescriptions": [
        "SimpleParsingDescription",
        "AdvancedParsingDescription"
      ]
    },
    {
      "Name": "Absolute Data Location",
      "Path": "D:/MyProjectFolder/MyDataFolder",
      "ExtensionFilters": [
        ".xml"
      ],
      "UsedParsingDescriptions": [
        "CombinedIdentifierParsingDescription",
        "RefCombinedIdentifierParsingDescription"
      ]
    }
  ],
  "DataParsingDescriptions": [
    {
      "Name": "SimpleParsingDescription",
      "BaseExpression": "//xmlAttribute[name and guid]",
      "EntryIdentifierExpression": "./guid/@value",
      "ReferencedIdentifierExpressions": [],
      "NameExpression": "./name/@value",
      "ParentNameExpression": "name(..)",
      "SubTypeExpression": "name(../..)"
    },
    {
      "Name": "AdvancedParsingDescription",
      "TypeName": "AdvancedData",
      "BaseExpression": "//*[guid and name and (subType or type)]",
      "EntryIdentifierExpression": "./guid",
      "ReferencedIdentifierExpressions": [
        "./@reference_guid",
        "./@link_guid",
        "./@domain_guid",
      ],
      "NameExpression": "./name",
      "ParentIdentifierExpression": "./@parent_guid",
      "SubTypeExpression": "./subType | ./type"
    },
    {
      "Name": "CombinedIdentifierParsingDescription",
      "BaseExpression": "//*[name and id]",
      "EntryIdentifierExpression": "./name/@value | ./id/@value",
      "ReferencedIdentifierExpressions": [],
      "NameExpression": "./name/@value",
      "ParentNameExpression": "name(..)",
      "SubTypeExpression": "name(..)"
    },
    {
      "Name": "RefCombinedIdentifierParsingDescription",
      "BaseExpression": "//myAttribute[name]",
      "EntryIdentifierExpression": "./@name",
      "ReferencedIdentifierExpressions": [
        "./name/@value | ./id/@value"
      ],
      "NameExpression": "./name/@value",
      "ParentNameExpression": "name(..)",
      "SubTypeExpression": "name(..)"
    },
  ],
  "GuidFieldIdentifiers": [
    "_guid"
  ],
  "DataEditorServerUri": "ws://localhost:9000"
}
```