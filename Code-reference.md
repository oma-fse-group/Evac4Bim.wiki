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

Each command consists of a class inheriting the **IExternalCommand** interface and implements the **Execute** method which is called by Revit after the user runs it. The main argument of the **Execute** is an **ExternalCommandData** object which gives access to the current Revit Document, UI and Project. 

The logic of each command/class is described in comments written throughout the code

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
| CmdImportParameter.cs  | Content Cell  |
| CmdLaunchResults.cs  | Content Cell  |
| CmdLoadParameters.cs  | Content Cell  |
| CmdMakePaths.cs  | Content Cell  |
| CmdPlotCharts.cs  | Content Cell  |
| CmdRenameItems.cs  | Content Cell  |
| CmdResultAnimation.cs  | Content Cell  |



## Configuration files 

