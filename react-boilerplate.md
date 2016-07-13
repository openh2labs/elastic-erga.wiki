# What is react-boilerplate?
This is the folder where all development is initiated for React based components to be used within the Laravel framework folder. The current workflow is: 

1. develop a component in react-boilerplate
2. run the build process within the folder to export all assets to Laravel.

## The architecture

### Prerequisites
* node cli installed on machine (version 6+)

### Setup
to get going after satisfying the prerequisites, navigate to `elastic-erga/react-boilerplate/` directory and run `npm i` from the command line. This will install all the dependencies for your version of node to `elastic-erga/react-boilerplate/node_modules`.

### Tech stack
React (UI)
React-Router (component mapping to url segment)
Redux (internal data management)

### Build & Helpers 
Whilst developing the environment has been configured to support all ECMAScript 2015 features & SASS all preprocessed by Webpack. To add newer ECMAScript support run `npm i` + (name of babel plugin or preset), then add these references to the `.babelrc` file. please see [https://babeljs.io/docs/plugins/](https://babeljs.io/docs/plugins/) for more details.

### Component Development
Each component should have its own base folder that holds its own assets. The folder should be created in `elastic-erga/react-boilerplate/components`. Assets should include SASS & JS. 

Note: images have not yet been used on the project. Therefore implementation of images would require an additional config step added in the webpack config.

When requiring data for the component Redux has been included using the best practices from [http://redux.js.org/index.html](http://redux.js.org/index.html)




