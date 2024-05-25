# Data Management

While most web applications utilize some form of database, our application relies on having the user import the data required for a VFE through dragging the zip file into the assets dropzone on the main page. Once imported, the data is stored in the browser using a library called ['localForage'](https://github.com/localForage/localForage). 

## Why localForage?
We decided against utilizing a dedicated backend because our project relies heavily on assets such as images and videos. Our research found that managing and storing these assets would require a paid service. Relying on the user to add the assets to the browser that would then be stored in the browser let us create an application that does not have any cost for managing out data. 

We specifically chose localForage due to it being fully asynchronous and its capability for managing the projects json data file.