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

| First Header  | Second Header |
| ------------- | ------------- |
| CmdBuildingGroup.cs  | Content Cell  |
| CmdCreateSchedules.cs  | Content Cell  |
| CmdEditOccupantProfiles.cs  | Content Cell  |
| CmdEditParameters.cs  | Content Cell  |
| CmdEditRoomFunction.cs  | Content Cell  |
| CmdExportIfc.cs  | Content Cell  |
| CmdGenerateInputFile.cs  | Content Cell  |
| CmdIBCCheck.cs  | Content Cell  |
| CmdImportParameter.cs  | Content Cell  |
| CmdLaunchResults.cs  | Content Cell  |
| CmdLoadParameters.cs  | Content Cell  |
| CmdMakePaths.cs  | Content Cell  |
| CmdPlotCharts.cs  | Content Cell  |
| CmdRenameItems.cs  | Content Cell  |
| CmdResultAnimation.cs  | Content Cell  |



## Configuration files 

