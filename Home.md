Welcome to the wedding-lucky-draw wiki!



# Brief

The methods and properties described in this section are common to all **test objects**.

## Method List

|            ***Method List***             | ***Support FastRun*** |
|------------------------------------------|-----------------------|
| [CaptureBitmap](#CaptureBitmap)          |          ✔️           |
| Check                                    |          ❌           |
| CheckProperty                            |          ✔️            |
| ChildObjects                             |          ✔️            |
| [GetAllROProperties](#GetAllROProperties)|          ✔️           |
| [GetROProperties](#GetROProperties)      |          ✔️           |
| [GetROProperty](#GetROProperty)          |          ✔️           |
| GetTOProperties                          |          ❌           |
| GetTOProperty                            |          ❌           |
| Highlight                                |          ✔️           |
| Output                                   |          ❌           |
| RefreshObject                            |          ✔️           |
| SetTOProperty                            |          ❌           |
| ToString                                 |          ❌           |
| WaitProperty                             |          ✔️            |
---

## Property List

|            ***Property List***           | ***Support FastRun*** |
|------------------------------------------|-----------------------|
| [Exist](#Exist)                          |          ✔️           |
| Object Property                          |          ❌           |

---

### CaptureBitmap

* ***UFT script***
```javascript
//http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html
Browser("Table with objects").Page("Table with objects").WebCheckBox("C1").CaptureBitmap "c:\temp\tmp.bmp", True
```

<details>
    <summary>Request</summary>

```javascript
{
   "action" : {
      "method" : "CaptureBitmap",
      "unnamedArguments" : [ "c:\\temp\\tmp.bmp", -1, 0 ]
   },
   "testObject" : {
      "Description properties" : {
         "additionalInfo" : {
            "abs_x" : 0,
            "abs_y" : 0,
            "height" : 865,
            "width" : 856
         },
         "mandatory" : {
            "micclass" : "Browser"
         }
      },
      "child" : {
         "Description properties" : {
            "additionalInfo" : {
               "abs_x" : 4,
               "abs_y" : 160,
               "height" : 701,
               "width" : 848
            },
            "mandatory" : {
               "micclass" : "Page"
            }
         },
         "child" : {
            "Description properties" : {
               "mandatory" : {
                  "_xpath" : "//TD/FORM/P[normalize-space()=\"CheckBox 1\"]/INPUT[1]",
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox"
               }
            }
         }
      },
      "commChannel" : {
         "browserId" : 2,
         "commChannelId" : 197680,
         "hwnd" : 132184,
         "objectType" : -1
      },
      "runtimeId" : 2
   }
}
```
</details>

<details>
    <summary>Response</summary>

```javascript
{
   "action" : {
      "method" : "CaptureBitmap",
      "unnamedArguments" : [ "c:\\temp\\tmp.bmp", -1, 0 ]
   },
   "error" : {
      "code" : 0,
      "message" : "Step passed",
      "status" : "OK"
   },
   "status" : "OK",
   "testObject" : {
      "Description properties" : {
         "additionalInfo" : {
            "abs_x" : 0,
            "abs_y" : 0,
            "height" : 865,
            "width" : 856
         },
         "mandatory" : {
            "micclass" : "Browser"
         },
         "smart identification" : {
            "micclass" : "Browser",
            "name" : "Table with objects",
            "number of tabs" : 1,
            "openedbytestingtool" : false,
            "opentitle" : "Table with objects",
            "openurl" : "http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html",
            "title" : "Table with objects"
         }
      },
      "child" : {
         "Description properties" : {
            "additionalInfo" : {
               "abs_x" : 4,
               "abs_y" : 160,
               "height" : 701,
               "width" : 848
            },
            "mandatory" : {
               "micclass" : "Page"
            },
            "smart identification" : {
               "micclass" : "Page",
               "title" : "Table with objects",
               "url" : "http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html"
            }
         },
         "child" : {
            "Description properties" : {
               "additionalInfo" : {
                  "abs_x" : 309,
                  "abs_y" : 250,
                  "height" : 13,
                  "width" : 13
               },
               "mandatory" : {
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox"
               },
               "smart identification" : {
                  "class" : "",
                  "html id" : "",
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox",
                  "value" : "on",
                  "visible" : true
               }
            }
         }
      },
      "commChannel" : {
         "browserId" : 2,
         "commChannelId" : 197680,
         "hwnd" : 132184,
         "objectType" : -1
      },
      "runtimeId" : 2
   },
   "version" : 1
}
```
</details>

---

### GetAllROProperties

* ***UFT script***
```javascript
//http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html
Set Props = Browser("Table with objects").Page("Table with objects").WebCheckBox("C1").GetAllROProperties
NumberOfProperties = Props.Count
For i = 0 To NumberOfProperties - 1
    Print Props(i).Name & ": " & Props(i).Value
Next
```

<details>
    <summary>Request</summary>

```javascript
{
   "action" : {
      "method" : "GetAllROProperties",
      "unnamedArguments" : [
         [
            "abs_x",
            "abs_y",
            "acc_name",
            "checked",
            "class",
            "css",
            "disabled",
            "height",
            "html id",
            "html tag",
            "innerhtml",
            "innertext",
            "name",
            "outerhtml",
            "outertext",
            "role",
            "title",
            "type",
            "value",
            "visible",
            "width",
            "x",
            "xpath",
            "y"
         ]
      ]
   },
   "testObject" : {
      "Description properties" : {
         "additionalInfo" : {
            "abs_x" : 0,
            "abs_y" : 0,
            "height" : 865,
            "width" : 856
         },
         "mandatory" : {
            "micclass" : "Browser"
         }
      },
      "child" : {
         "Description properties" : {
            "mandatory" : {
               "micclass" : "Page"
            }
         },
         "child" : {
            "Description properties" : {
               "mandatory" : {
                  "_xpath" : "//TD/FORM/P[normalize-space()=\"CheckBox 1\"]/INPUT[1]",
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox"
               }
            }
         }
      },
      "commChannel" : {
         "browserId" : 2,
         "commChannelId" : 197680,
         "hwnd" : 132184,
         "objectType" : -1
      },
      "runtimeId" : 2
   }
}
```
</details>

<details>
    <summary>Response</summary>

```javascript
{
   "action" : {
      "method" : "GetAllROProperties",
      "unnamedArguments" : [
         [
            "abs_x",
            "abs_y",
            "acc_name",
            "checked",
            "class",
            "css",
            "disabled",
            "height",
            "html id",
            "html tag",
            "innerhtml",
            "innertext",
            "name",
            "outerhtml",
            "outertext",
            "role",
            "title",
            "type",
            "value",
            "visible",
            "width",
            "x",
            "xpath",
            "y"
         ]
      ]
   },
   "error" : {
      "code" : 0,
      "message" : "Step passed",
      "status" : "OK"
   },
   "result" : {
      "abs_x" : 309,
      "abs_y" : 250,
      "acc_name" : "",
      "checked" : 0,
      "class" : "",
      "css" : "html > body > table:nth-child(1) > tbody > tr:nth-child(3) > td:nth-child(3) > form > p:nth-child(1) > input[type=\"checkbox\"]",
      "disabled" : 0,
      "height" : 13,
      "html id" : "",
      "html tag" : "INPUT",
      "innerhtml" : "",
      "innertext" : "",
      "name" : "C1",
      "outerhtml" : "<input type=\"checkbox\" name=\"C1\">",
      "outertext" : "",
      "role" : "",
      "title" : "",
      "type" : "checkbox",
      "value" : "on",
      "visible" : true,
      "width" : 13,
      "x" : 305,
      "xpath" : "//TD/FORM/P[normalize-space()=\"CheckBox 1\"]/INPUT[1]",
      "y" : 90
   },
   "status" : "OK",
   "testObject" : {
      "Description properties" : {
         "additionalInfo" : {
            "abs_x" : 0,
            "abs_y" : 0,
            "height" : 865,
            "width" : 856
         },
         "mandatory" : {
            "micclass" : "Browser"
         },
         "smart identification" : {
            "micclass" : "Browser",
            "name" : "Table with objects",
            "number of tabs" : 1,
            "openedbytestingtool" : false,
            "opentitle" : "Table with objects",
            "openurl" : "http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html",
            "title" : "Table with objects"
         }
      },
      "child" : {
         "Description properties" : {
            "additionalInfo" : {
               "abs_x" : 4,
               "abs_y" : 160,
               "height" : 701,
               "width" : 848
            },
            "mandatory" : {
               "micclass" : "Page"
            },
            "smart identification" : {
               "micclass" : "Page",
               "title" : "Table with objects",
               "url" : "http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html"
            }
         },
         "child" : {
            "Description properties" : {
               "additionalInfo" : {
                  "abs_x" : 309,
                  "abs_y" : 250,
                  "acc_name" : "",
                  "checked" : 0,
                  "class" : "",
                  "css" : "html > body > table:nth-child(1) > tbody > tr:nth-child(3) > td:nth-child(3) > form > p:nth-child(1) > input[type=\"checkbox\"]",
                  "disabled" : 0,
                  "height" : 13,
                  "html id" : "",
                  "html tag" : "INPUT",
                  "innerhtml" : "",
                  "innertext" : "",
                  "name" : "C1",
                  "outerhtml" : "<input type=\"checkbox\" name=\"C1\">",
                  "outertext" : "",
                  "role" : "",
                  "title" : "",
                  "type" : "checkbox",
                  "value" : "on",
                  "visible" : true,
                  "width" : 13,
                  "x" : 305,
                  "xpath" : "//TD/FORM/P[normalize-space()=\"CheckBox 1\"]/INPUT[1]",
                  "y" : 90
               },
               "mandatory" : {
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox"
               },
               "smart identification" : {
                  "class" : "",
                  "html id" : "",
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox",
                  "value" : "on",
                  "visible" : true
               }
            }
         }
      },
      "commChannel" : {
         "browserId" : 2,
         "commChannelId" : 197680,
         "hwnd" : 132184,
         "objectType" : -1
      },
      "runtimeId" : 2
   },
   "version" : 1
}
```
</details>

---

### GetROProperties

* ***UFT script***
```javascript
//http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html
Dim arr
arr = Array("abs_x", "abs_y")
Set Props = Browser("Table with objects").Page("Table with objects").WebCheckBox("C1").GetROProperties(arr)
NumberOfProperties = Props.Count
For i = 0 To NumberOfProperties - 1
    Print Props(i).Name & ": " & Props(i).Value
Next
```

<details>
    <summary>Request</summary>

```javascript
{
   "action" : {
      "method" : "GetROProperties",
      "unnamedArguments" : [
         [ "abs_x", "abs_y" ]
      ]
   },
   "testObject" : {
      "Description properties" : {
         "additionalInfo" : {
            "abs_x" : 0,
            "abs_y" : 0,
            "height" : 865,
            "width" : 856
         },
         "mandatory" : {
            "micclass" : "Browser"
         }
      },
      "child" : {
         "Description properties" : {
            "mandatory" : {
               "micclass" : "Page"
            }
         },
         "child" : {
            "Description properties" : {
               "mandatory" : {
                  "_xpath" : "//TD/FORM/P[normalize-space()=\"CheckBox 1\"]/INPUT[1]",
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox"
               }
            }
         }
      },
      "commChannel" : {
         "browserId" : 2,
         "commChannelId" : 197680,
         "hwnd" : 132184,
         "objectType" : -1
      },
      "runtimeId" : 2
   }
}
```
</details>

<details>
    <summary>Response</summary>

```javascript
{
   "action" : {
      "method" : "GetROProperties",
      "unnamedArguments" : [
         [ "abs_x", "abs_y" ]
      ]
   },
   "error" : {
      "code" : 0,
      "message" : "Step passed",
      "status" : "OK"
   },
   "result" : {
      "abs_x" : 309,
      "abs_y" : 250
   },
   "status" : "OK",
   "testObject" : {
      "Description properties" : {
         "additionalInfo" : {
            "abs_x" : 0,
            "abs_y" : 0,
            "height" : 865,
            "width" : 856
         },
         "mandatory" : {
            "micclass" : "Browser"
         },
         "smart identification" : {
            "micclass" : "Browser",
            "name" : "Table with objects",
            "number of tabs" : 1,
            "openedbytestingtool" : false,
            "opentitle" : "Table with objects",
            "openurl" : "http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html",
            "title" : "Table with objects"
         }
      },
      "child" : {
         "Description properties" : {
            "additionalInfo" : {
               "abs_x" : 4,
               "abs_y" : 160,
               "height" : 701,
               "width" : 848
            },
            "mandatory" : {
               "micclass" : "Page"
            },
            "smart identification" : {
               "micclass" : "Page",
               "title" : "Table with objects",
               "url" : "http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html"
            }
         },
         "child" : {
            "Description properties" : {
               "additionalInfo" : {
                  "abs_x" : 309,
                  "abs_y" : 250,
                  "height" : 13,
                  "width" : 13
               },
               "mandatory" : {
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox"
               },
               "smart identification" : {
                  "class" : "",
                  "html id" : "",
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox",
                  "value" : "on",
                  "visible" : true
               }
            }
         }
      },
      "commChannel" : {
         "browserId" : 2,
         "commChannelId" : 197680,
         "hwnd" : 132184,
         "objectType" : -1
      },
      "runtimeId" : 2
   },
   "version" : 1
}
```
</details>

---

### GetROProperty

* ***UFT script***
```javascript
//http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html
print Browser("Table with objects").Page("Table with objects").WebCheckBox("C1").GetROProperty("xpath")
```

<details>
    <summary>Request</summary>

```javascript
{
   "action" : {
      "method" : "GetROProperty",
      "unnamedArguments" : [ "xpath" ]
   },
   "testObject" : {
      "Description properties" : {
         "additionalInfo" : {
            "abs_x" : 0,
            "abs_y" : 0,
            "height" : 865,
            "width" : 856
         },
         "mandatory" : {
            "micclass" : "Browser"
         }
      },
      "child" : {
         "Description properties" : {
            "mandatory" : {
               "micclass" : "Page"
            }
         },
         "child" : {
            "Description properties" : {
               "mandatory" : {
                  "_xpath" : "//TD/FORM/P[normalize-space()=\"CheckBox 1\"]/INPUT[1]",
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox"
               }
            }
         }
      },
      "commChannel" : {
         "browserId" : 2,
         "commChannelId" : 197680,
         "hwnd" : 132184,
         "objectType" : -1
      },
      "runtimeId" : 2
   }
}
```
</details>

<details>
    <summary>Response</summary>

```javascript
{
   "action" : {
      "method" : "GetROProperty",
      "unnamedArguments" : [ "xpath" ]
   },
   "error" : {
      "code" : 0,
      "message" : "Step passed",
      "status" : "OK"
   },
   "result" : {
      "xpath" : "//TD/FORM/P[normalize-space()=\"CheckBox 1\"]/INPUT[1]"
   },
   "status" : "OK",
   "testObject" : {
      "Description properties" : {
         "additionalInfo" : {
            "abs_x" : 0,
            "abs_y" : 0,
            "height" : 865,
            "width" : 856
         },
         "mandatory" : {
            "micclass" : "Browser"
         },
         "smart identification" : {
            "micclass" : "Browser",
            "name" : "Table with objects",
            "number of tabs" : 1,
            "openedbytestingtool" : false,
            "opentitle" : "Table with objects",
            "openurl" : "http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html",
            "title" : "Table with objects"
         }
      },
      "child" : {
         "Description properties" : {
            "additionalInfo" : {
               "abs_x" : 4,
               "abs_y" : 160,
               "height" : 701,
               "width" : 848
            },
            "mandatory" : {
               "micclass" : "Page"
            },
            "smart identification" : {
               "micclass" : "Page",
               "title" : "Table with objects",
               "url" : "http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html"
            }
         },
         "child" : {
            "Description properties" : {
               "additionalInfo" : {
                  "abs_x" : 309,
                  "abs_y" : 250,
                  "height" : 13,
                  "width" : 13,
                  "xpath" : "//TD/FORM/P[normalize-space()=\"CheckBox 1\"]/INPUT[1]"
               },
               "mandatory" : {
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox"
               },
               "smart identification" : {
                  "class" : "",
                  "html id" : "",
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox",
                  "value" : "on",
                  "visible" : true
               }
            }
         }
      },
      "commChannel" : {
         "browserId" : 2,
         "commChannelId" : 197680,
         "hwnd" : 132184,
         "objectType" : -1
      },
      "runtimeId" : 2
   },
   "version" : 1
}
```
</details>

---

### Exist

* ***UFT script***
```javascript
//http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html
print Browser("Table with objects").Page("Table with objects").WebCheckBox("C1").Exist
```

<details>
    <summary>Request</summary>

```javascript
{
   "action" : {
      "method" : "Exist",
      "unnamedArguments" : [ 0 ]
   },
   "testObject" : {
      "Description properties" : {
         "additionalInfo" : {
            "abs_x" : 0,
            "abs_y" : 0,
            "height" : 865,
            "width" : 856
         },
         "mandatory" : {
            "micclass" : "Browser"
         }
      },
      "child" : {
         "Description properties" : {
            "mandatory" : {
               "micclass" : "Page"
            }
         },
         "child" : {
            "Description properties" : {
               "mandatory" : {
                  "_xpath" : "//TD/FORM/P[normalize-space()=\"CheckBox 1\"]/INPUT[1]",
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox"
               }
            }
         }
      },
      "commChannel" : {
         "browserId" : 2,
         "commChannelId" : 197680,
         "hwnd" : 132184,
         "objectType" : -1
      },
      "runtimeId" : 2
   }
}
```
</details>

<details>
    <summary>Response</summary>

```javascript
{
   "action" : {
      "method" : "Exist",
      "unnamedArguments" : [ 0 ]
   },
   "error" : {
      "code" : 0,
      "message" : "Step passed",
      "status" : "OK"
   },
   "status" : "OK",
   "testObject" : {
      "Description properties" : {
         "additionalInfo" : {
            "abs_x" : 0,
            "abs_y" : 0,
            "height" : 865,
            "width" : 856
         },
         "mandatory" : {
            "micclass" : "Browser"
         },
         "smart identification" : {
            "micclass" : "Browser",
            "name" : "Table with objects",
            "number of tabs" : 1,
            "openedbytestingtool" : false,
            "opentitle" : "Table with objects",
            "openurl" : "http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html",
            "title" : "Table with objects"
         }
      },
      "child" : {
         "Description properties" : {
            "additionalInfo" : {
               "abs_x" : 4,
               "abs_y" : 160,
               "height" : 701,
               "width" : 848
            },
            "mandatory" : {
               "micclass" : "Page"
            },
            "smart identification" : {
               "micclass" : "Page",
               "title" : "Table with objects",
               "url" : "http://mama.swinfra.net/war/sources/Tables/AutoTestTable.html"
            }
         },
         "child" : {
            "Description properties" : {
               "additionalInfo" : {
                  "abs_x" : 309,
                  "abs_y" : 250,
                  "height" : 13,
                  "width" : 13
               },
               "mandatory" : {
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox"
               },
               "smart identification" : {
                  "class" : "",
                  "html id" : "",
                  "html tag" : "INPUT",
                  "micclass" : "WebCheckBox",
                  "name" : "C1",
                  "type" : "checkbox",
                  "value" : "on",
                  "visible" : true
               }
            }
         }
      },
      "commChannel" : {
         "browserId" : 2,
         "commChannelId" : 197680,
         "hwnd" : 132184,
         "objectType" : -1
      },
      "runtimeId" : 2
   },
   "version" : 1
}
```
</details>

---