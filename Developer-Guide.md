## Getting Started

Nodejs is required to run commands for this project. The latest version can be found [here](https://nodejs.org/en)

### Below are the steps required in order to get started working on the project. 

Clone the repository to your machine using your preferred method. Commonly done through:
```
git clone https://github.com/kingsawpdx/virtualFieldEnvironments.git
```
Install npm dependencies
```
npm install
```
To view your local changes in a browser, run the command: 
```
npm run dev
```

Troubleshooting: If you have errors you may need to update node.js on your local machine
```
node -v
nvm install --lts
nvm alias default v20.11.1
npm install -g npm@latest
npm i
```


***


### Technical Project Information

This project was created by a team at Portland State's Winter 2023/Spring 2024 for a computer science senior capstone project. 
The project is a React application that was created utilizing TypeScript and built initially by Vite.

### React Photosphere Viewer

This project is built upon a react library called 'react-photo-sphere-viewer'. The repository and documenatation for this can be found [here.](https://github.com/elius94/react-photo-sphere-viewer)
React photosphere viewer provides many core features that we based project functionality on including:
* Displaying and manipulating 3D panoramic images as photospheres.
* Displaying and handling hotspots.
* Navigation map functionality.
* Transitioning between photospheres. 
* etc.

A list of our project dependencies can be found in our [package.json](https://github.com/kingsawpdx/virtualFieldEnvironments/blob/main/package.json) file.