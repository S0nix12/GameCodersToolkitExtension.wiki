To properly work with the Data Reference Finder, you need to create a configuration for it.
The configuration will tell the tool where to find your data and how it can be parsed. (Note only XML data parsing is supported)
The config itself is written in Json format.

# Configuration Parts
## Data Location Entries
These define a list of locations in which the data for your project is defined.
You can use relative paths (relative to your Solution File) or absolute paths.

### Properties
1. Name - A name to identify your data location entry
2. Path - Path on to your data files. Can be a relative path to your Solution or an absolute path
3. ExtensionFilters - A list of file extensions which are relevant data files. Leaving this empty will include all files. Note that actual parsing of data is only supported for XML files
4. UsedParsingDescriptions - A list of parsing descriptions which are applied to files in this location. Parsing descriptions are defined later in the config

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