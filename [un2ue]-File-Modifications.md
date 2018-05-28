# File Modifications
| How to | Steps | Side Notes |
| --- | --- | --- |
| Delete a c++ class |Method 1: <ol> <li> Close Visual Studio & Unreal Editor </li><li> In your project's source folder (ex: C:/[project_name]/source/[project_name]),**delete the "unwanted classes'" header(h) and source(cpp) file** </li><li> Open the [projectname]**.sln** file in visual studio, and build</li><li> Open Unreal Editor, and the file should be gone </li></ol> Method 2: <ol> <li> Close Visual Studio & Unreal Editor </li><li> In your project folder,** delete the intermediate folder**.  </li><li> Right click the [projectname]**.uproject** file </li><li> Select **Generate Visual Studio Project File** </li><li> Open the [projectname]**.sln** file in visual studio, and build</li><li> Open Unreal Editor, and the file should be gone </li></ol> | If going to make a plugin that allows people to delete file in the content browswer, consider the dependencies of "unwanted classes". | 


