  
***
In the "View" Tab, "Load Layers" sub-tab, press the pushbutton corresponding to the type of Gerber or Excellon file to load.  
  
![Load Top Example](./images/how_to_load_gerber_excellon_layers/001_Init_View.PNG "Load Layer Tab initial state.")  
  
The available choices are:  
  
- Top -> Load the Top Layer Gerber File  
- Bottom -> Load the Bottom Layer Gerber File  
- Profile -> Load the Profile Layer Gerber File  
- Drill -> Load the Drill Layer Excellon File  
  
It is important to load the correct gerber/excellon for every layer,
since every choice give access to different parameters for the geometry to generate.  
This means, that also if it is possible to load a profile gerber as TOP, it is incorrect,
since the top and profile machining use different parameters.  
  
Pressing one of the buttons reserved for this choice brings up a "File Open" dialog window, 
whose graphic depends on the operating system in use, and this allows to navigate and select the file to load.  
  
As an example let us try to load a top gerber file:  
  
![Load Top Select](./images/how_to_load_gerber_excellon_layers/002_Open_File.PNG "Select TOP Layer.")  
  
After the file has been selected, press the Open button.  
For our example to loaded top layer looks like this:  
  
![Load Top Loaded](./images/how_to_load_gerber_excellon_layers/003_Loaded_Top.PNG "Loaded TOP Layer.")  
  
We can also load other layers at the same time.  
Following in our example, let us try to load also the bottom layer.  
We press the BOTTOM button, and the selection interface opens:  
  
![Load Bottom Select](./images/how_to_load_gerber_excellon_layers/004_Open_Bottom.PNG "Select BOTTOM Layer.")  
  
After loading the bottom layer we are able to visualize both the top and the bottom layer at the same time.  
  
![Load Bottom Loaded](./images/how_to_load_gerber_excellon_layers/005_Loaded_Top_and_Bottom.PNG "Loaded BOTTOM Layer.")  
  
In the same way, we can load the profile gerber:  
  
![Load Profile Loaded](./images/how_to_load_gerber_excellon_layers/006_Loaded_Top_Bottom_Profile.PNG "Loaded PROFILE Layer.")  
  
To load the drill excellon files the procedure is the same, with the exception that the selection interface
shows only Excellon files as default.  
  
![Load Drill Select](./images/how_to_load_gerber_excellon_layers/007_Open_Drill.PNG "Select DRILL Layer.")  
  
Opening the Drill layer, after a few seconds the layers should appear.  
  
![Load Drill Loaded](./images/how_to_load_gerber_excellon_layers/008_Loaded_Top_Bottom_Profile_Drill.PNG "Loaded DRILL Layer.")  
  
All the layers are visualized with a TOP view, but we can also press the "Bottom View" button 
to view the layers from the bottom side:  
  
![Load Bottom_View](./images/how_to_load_gerber_excellon_layers/009_BV_Loaded_Top_Bottom_Profile_Drill.PNG "Layers bottom view.")  
  
The "Clear All" pushbutton removes all the layers previously loaded.  
The "View" checkboxes allow to hide or show the single layer or all the layers.  
We can hide/show every single layer by unchecking/checking the checkbox correspondent to each layer (aligned to the pushbuttons).  
We can hide/show all the layers at a time by unchecking/checking the checkbox aligned to the "Clear All" pushbutton.  
  
Once the layers are loaded we may select the "CREATE JOB" sub-tab to create the machining files.  
  
