## Summary
This is a short overview on the source code for the Evac4Bim Revit add-in. 
This add-in was developed using Revit API in the Visual Studio .Net environment. 

## References
Here are some useful resources and documentation : 

- [Revit Developer Center](https://www.autodesk.com/developer-network/platform-technologies/revit)
- [Revit API tutorial](https://knowledge.autodesk.com/search-result/caas/simplecontent/content/my-first-revit-plug-overview.html)
- [Revit API Developers Guide](https://help.autodesk.com/view/RVT/2021/ENU/?guid=Revit_API_Revit_API_Developers_Guide_html)
- [Revit SDK samples](https://github.com/jeremytammik/RevitSdkSamples)
- [Training material](https://github.com/ADN-DevTech/RevitTrainingMaterial)
- [API documentation](https://www.revitapidocs.com/)

## Structure 
The main entry point to the program is the **Evac4Bim.MainApp** class. This class sets up the UI in Revit and includes calls to different "standalone" commands. 

The standalone commands can execute several tasks such as reading files, defining new shared parameters, lookup and edit parameters ,etc. They make use of the methods and objects offered by the Revit API. 

Each command consists of a class inheriting the **IExternalCommand** interface and implementing the **Execute** method which is called by Revit after the user runs it. The main argument of the **Execute** command is an **ExternalCommandData** object which gives access to the current Revit Document, UI and Project. 

The logic of each command/class is described in the comments written throughout the code

Here is a summary of the standalone commands 

| Class  | Description |
| ------------- | ------------- |
| CmdBuildingGroup.cs  | This class allows the user to define the building group of the model. Then, it initializes variables which depend on the building group such as max travel distance and width per occupant  |
| CmdCreateSchedules.cs  | This class creates schedules  in the Revit UI to display simulation results that were imported  |
| CmdEditOccupantProfiles.cs  | This class enables the user to edit/store occupant profiles in the model  |
| CmdEditParameters.cs  | This class schedules the fields that need to be edited prior the prescriptive check  |
| CmdEditRoomFunction.cs  | This class allows the user to define the function of a room. Then, it initializes variables which depend on the room function such as AreaPerOccupantSpace, load factor  |
| CmdExport.cs  | This class provides a shortcut for calling the IFC exporter. The IFC exporter must be loaded into Revit - at startup - through a separate addin. This class calls the exporter with pre-defiend parameters. It will intercept the export and fill empty fields with default values |
| CmdGenerateInputFile.cs  | This class allows user to export an extended pathfinder input file. The original input file (containing the geometry) is selected by the user then additional properties -extracted from the model - are appended to the input file  |
| CmdIBCCheck.cs  | This class performs an automated review of specific IBC prescriptions related to fire evacuation. It checks various requirements at different levels : space => storey => stair => building. The results are displayed in the form of text notes, color schemes and object coloring (doors and stairs)|
| CmdImportParameter.cs  | This class imports simulation results and stores them in shared parameters|
| CmdLaunchResults.cs  | This class enables the user to launch Pathfinder results from the Revit UI (The path to the binary must be defined first in the project parameters => PathfinderResultsBinary)  |
| CmdLoadParameters.cs  | This class loads shared parameters in the Revit project. The shared parameters are parsed from a CSV file which contains name, type and applicable category  |
| CmdMakePaths  | This class generates travel paths from rooms to a specified exit. It can also store the horizontal travel distance |
| CmdSelectPreferredExit  | This class allows user to assign an exit to a selected room  |
| CmdSelectPreferredStair  | This class allows user to assign a stairway to different rooms
| CmdAssignLinkedComponent  | This class allows to link individual stairs part of a multi-storey system in order to compute the vertical travel distance
| CmdPlotCharts.cs  | This class plots various charts from imported simulation results  |
| CmdRenameItems.cs  | This class sets the parameter "IfcName" for elements such as doors and rooms. The name includes the id of the element in the Revit model. The name is stored in the ifc model and used to query the elements when importing results  |
| CmdResultAnimation  | This project includes classes implementing the animation of simulation results via a modeless dialog |

## Configuration files 
This is a summary of the configuration files. These files are used to store properties and tabulated data so it can be parsed by the add-in. 

| File  | Description |
| ------------- | ------------- |
| building-group.csv | List of Building Groups according to the IBC code* |
| room-functions.csv | List of Room Functions and corresponding Occupant Load Factors according to IBC code (sqm/occupant) |
| shared-pramas-list.csv | List of shared parameters that can be imported into Revit by the add-in. It includes the definition and default values  |
| Table-1006.2.1.csv | Copy of the Table n°1006.2.1 from the IBC code* in CSV format |
| Table-1017-2.csv | Copy of the Table n°1017.2 from the IBC code* in CSV format  |

*[International Building Code](https://codes.iccsafe.org/content/IBC2018P5)
