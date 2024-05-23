## What is the editor?

The editor is one of the primary ways to use the software. Through the editor, you are able to create a new Virtual Field Environment or modify an existing VFE that you have. 

Below are detailed ways to utilize the editor based on topic:

### Photospheres
Though the editor you can add new photospheres to your VFE.
To add a new photosphere you must add a photosphere name, a panoramic image to be used as the photospheres background, and optionally you can add background audio and photosphere map coordinates for the photosphere to be displayed on the map.

### Hotspots
Through the editor you can add new hotspots to your VFE.
To add a hotspot, first click in the photosphere where you want the hotspot to be located.
Then add a tooltip and select what type of hotspot you want to add.

Some hotspots are able to utilize data through a link to the source or through importing the data through a path to the data on your machine. This data is stored in the hotspot as an 'Asset'. To differentiate between local data or links to the data, you can pick between a LocalAsset or a NetworkAsset.

Below are the types of hotspots and the required information needed to add them to the photosphere:
* #### Image
  - The Image hotspot type allows you to import images from your computer.
  - It also has support for 'nesting' image hotspots. This means that you can add clickable locations to the image that will take you to another image hotspot thats data is stored within it. 

* #### Audio
   - The Audio hotspot type allows you to import audio from your computer and control the playback through the audio hotspot popover. This data is stored as an asset. For a list of supported audio formats and further information on the dependency used [click here](https://github.com/lhz516/react-h5-audio-player).

* #### Video
   - The Video hotspot type allows you to add a video through providing a link to the video, or by importing one that is stored on your computer. This data is stored as an asset. To find a list of supported video types and further details on the dependency used, [click here](https://github.com/cookpete/react-player).

* #### Document
   - The Document hotspot type allows you to add a document that you can view through a popover. To find a list of supported document types and further details on the dependency used, [click here](https://github.com/cyntler/react-doc-viewer).

* #### PhotosphereLink
   - The PhotosphereLink hotspot type allows you to add a hotspot that will take you from one photosphere in the VFE to another. The data required for this type is the name of the photosphere that you are traveling to. 

### Background Audio
Along with the audio hotspot type, you can add audio to a VFE through the use of background audio. Background audio is a non-required feature that each photosphere supports. Each photosphere can have different audio that can be added when created or modified through the editor. 

### Exporting
When you decide that you have finished creating your VFE, you can export your data through the export button in the editor. This downloads a zip file to your computer that contains a json file that holds the data for the data used to display your VFE.