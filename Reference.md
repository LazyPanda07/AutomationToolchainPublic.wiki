Plugin also add some functions that help with automation and JSON parsing and building.  

## Execute Process
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166687045-ed377a41-6014-4f5d-82e6-7261922c4735.png)
### Parameters
```Url``` Url to execute  
  
```Parameters``` Process parameters  
  
```Code``` Return code of process  
  
```Out Std``` Process output  
  
```Err Std``` Error output  
  
```Optional Working Directory``` Change working directory
### Output
```Return Value``` Is process successful


## Execute Shell Command
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166687488-e0064cb1-1745-474d-b26a-49fd01380d8b.png)
### Parameters
```Command``` Shell command  
  
```Parameters``` Shell parameters  
  
```Code``` Return code of command  
  
```Out Std``` Shell output  
  
```Err Std``` Error output  
  
```Optional Working Directory``` Change working directory
### Output
```Return Value``` Is starting shell process successful


## Execute PowerShell Command
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166811958-a70983ac-96a8-4425-965b-7694ad438e30.png)
### Parameters
```Command``` PowerShell command  
  
```Parameters``` PowerShell parameters  
  
```Code``` Return code of command  
  
```Out Std``` Shell output  
  
```Err Std``` Error output  
  
```Optional Working Directory``` Change working directory
### Output
```Return Value``` Is starting PowerShell process successful


## Run On Main Thread
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166688188-5af79202-36cb-4bf5-9d39-24747c46c5a1.png)
### Parameters
```Delegate``` Function to run in main thread


## Create folder
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166688446-ac4699c3-d435-4369-8bc8-288ae0c53fa4.png)
### Parameters
```Path to New Folder``` Path to folder to create  
### Output
```Return Value``` Full path to created folder or empty string if error occurred


## Create Folder Tree
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166689097-348fe66a-3ad8-425e-b73d-47e4ec7399c3.png)
### Parameters
```Path to Last Folder``` Path with all needed folders
### Output
```Return Value``` Full path to last created folder


## Create File
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166689637-e0f587d9-15dc-433a-a2f3-b18e809e80de.png)
### Parameters
```Path to Folder``` Path to existing folder  

```File Name``` Name of file to create  

```Extension``` File extension without .  

```Data``` File content in UTF8
### Output
```Return Value``` Is file created successful 


## Create File from Array
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166690567-05cc465f-bac2-436b-beb0-7103bdbdcdcf.png)
### Parameters
```Path to Folder``` Path to existing folder  

```File Name``` Name of file to create  

```Extension``` File extension without .  

```Data``` File content in UTF8
### Output
```Return Value``` Is file created successful 


## Read File
### Syntax
![image](https://user-images.githubusercontent.com/40473939/169516851-5f6e372f-3bc2-4ddf-8500-418836564c9a.png)
### Parameters
```Path to File``` Path to file  
  
```Data``` File content(passed by reference)
### Output
```Result Value``` Result of reading file


## Read File in Array
### Syntax
![image](https://user-images.githubusercontent.com/40473939/169517141-dc982139-1de0-462b-9603-0ed6f3c10377.png)
### Parameters
```Path to File``` Path to file  
  
```Data``` File content(passed by reference)
### Output
```Result Value``` Result of reading file


## Read Binary File in Array
### Syntax
![image](https://user-images.githubusercontent.com/40473939/169517587-5a2e7072-56ef-47c0-af9d-f1c89deba3ff.png)
### Parameters
```Path to File``` Path to file  
  
```Data``` File content(passed by reference)
### Output
```Result Value``` Result of reading file

## Delete File
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166690851-a87d5e22-8910-4af1-871c-7210a8259424.png)
### Parameters
```Path to File``` Path to file to delete
### Output
```Return Value``` Is file deleted


## Delete Files
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166691043-599b3a27-b7d0-4d6e-b107-8bcd5adb28ce.png)
### Parameters
```Path to Files``` Array of paths to files to delete
### Output
```Return Value``` Array of deletions results


## Rename
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166691696-fbbe38f0-c54b-4da4-ad27-e6483dc29f52.png)
### Parameters
```New Name``` New file or folder name
```Old Name``` Current file or folder name
```Path``` Path to file or folder to rename
### Output
```Return Value``` Result of renaming


## Move
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166691975-4f3f9384-12f2-4cb5-a5ee-7515650db7fd.png)
### Parameters
```New Path``` Path to move file 
  
```Old Path``` Current file path
### Output
```Result Value``` Result of moving


## Find Files
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166694924-21380663-6f4b-4a4e-9d4c-87c48eeaa3b1.png)
### Parameters
```Path to Folder``` Path to folder for finding  
  
```Extension``` File extension to find
### Output
```Files``` Array of found files


## Find Files Recursively
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166695549-15c3f8dd-79ae-4e63-aa5f-7929655cda8c.png)
### Parameters
```Path to Folder``` Path to folder for finding  
  
```Extension``` File extension to find
### Output
```Files``` Array of found files


## Iterate Files
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166695673-8d53db7e-83af-4be4-b1eb-d454e44c6559.png)
### Parameters
```Path to Folder``` Path to folder to iterate through  
  
```Delegate``` Called for each file


## Iterate Files Recursively
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166812044-a67dc567-b8e2-41b8-a622-2f738ebc4684.png)
### Parameters
```Path to Folder``` Path to folder to iterate through  
  
```Delegate``` Called for each file


## Iterate Folder
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166696502-429c97ac-f039-4d67-928e-fd116628732b.png)
### Parameters
```Path to Folder``` Path to folder to iterate through  
  
```Delegate``` Called for each file or folder


## Iterate Folder Recursively
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166696735-717286f2-1ae9-49b7-8c66-d84892074034.png)
### Parameters
```Path to Folder``` Path to folder to iterate through  
  
```Delegate``` Called for each file or folder


## Get Full Path
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166696880-5d06592c-7703-4511-850d-df9fb8fa2bbe.png)
### Parameters
```Path``` Path to convert to full path
### Output
```Return Value``` Full path


## Get Automation Toolchain Plugin Folder Full Path
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166697247-644238af-5cb6-4fba-b376-a830106912f8.png)
### Output
```Return Value``` Full path to plugin folder


## Get Project Name
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166697509-76c78be9-0b81-44ba-b1fa-2616b94a9c6e.png)
### Output
```Return Value``` Get project name


## Get Project Version
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166697740-f71b69df-3486-4cfd-9f3d-0a336113d7d2.png)
### Output
```Return Value``` Get project version


## Append Path
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166698003-27924be5-ce28-4ea5-ae26-95a17c6a05e0.png)
### Parameters
```Path``` Current path  
  
```Next``` Append path by using OS path separator
### Output
```Return Value``` Result of appending


## Get Path to Staged Builds Folder
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166698647-9ec9cd6e-f7e8-472e-bc0f-75b2e256edb6.png)
### Output
```Return Value``` Get pathToStagedBuildsFolder setting from ```automation_toolchain_settings.json```


## Get Is Relative Path to Staged Builds
### Syntax
![image](https://user-images.githubusercontent.com/40473939/166698934-9c9e0fbc-9ba8-4a5c-b957-5ed14fbc2bed.png)
### Output
```Return Value``` Get isRelativePathToStagedBuilds setting from ```automation_toolchain_settings.json```

## Create Blueprint Asset
### Syntax
![image](https://user-images.githubusercontent.com/40473939/236912324-2f5a75a7-76f6-4ea4-b1da-4b1c66c02e95.png)
### Parameters
```Blueprint Name``` Blueprint class name\
\
```Parent Class``` Parent class of created Blueprint class\
\
```Asset Path``` Path to new Blueprint class, starts with ```/Game/```\
\
```Open Editor After Creation``` Open Editor for that Blueprint class after creation
### Output
```Return Value``` Was Blueprint class asset created

## Create Blueprint Asset From Reference Path
### Syntax
![image](https://user-images.githubusercontent.com/40473939/236913237-cb9012ff-8242-4276-911f-9b0ae2945fcf.png)
### Parameters
```Blueprint Name``` Blueprint class name\
\
```Parent Class Path``` If parent is ```C++ class``` just copy reference from Editor, if parent is ```Blueprint class```, path to file in ```Asset Path``` form(```/Game/```)\
\
```Asset Path``` Path to new Blueprint class, starts with ```/Game/```\
\
```Open Editor After Creation``` Open Editor for that Blueprint class after creation
### Output
```Return Value``` Was Blueprint class asset created
