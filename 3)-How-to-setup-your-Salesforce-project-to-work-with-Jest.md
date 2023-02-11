# How to setup your Salesforce project to work with Jest

### Folder Structure Necessary for Jest  
Many people are under the impression that you require an SFDX project style folder structure for Jest to run. This is not the case. You just need to make sure a package.json file and an sfdx-project.json file have been generated in your local Salesforce project on your local machine and the package.json has all the correct dependencies. We will discuss both the SFDX and old file structure below as well as how to create a package.json file and an sfdx-project.json file.

***

### How to Create a package.json File

**_This step is only necessary if you are not using an SFDX Project_**

You must first have Node.js and NPM installed. If you have yet to do that, I have a <a href="https://github.com/Coding-With-The-Force/Salesforce-LWC-Jest-Testing-Guide/wiki/2)-How-to-install-Node.js-and-NPM-(Node-Package-Manager)" target="_blank">full guide here</a>.  

If you are working in a non-SFDX project or in an SFDX project that has deleted its package.json file, you will need to generate a new one. To generate a new file, open up the console in your IDE of choice (IntelliJ or VSCode for example) and run one of the following commands in the console (either option you choose will generate the correct file):  

1) The following command generates a package.json file in your project with sensible defaults for your package.json based on the contents of your project: npm init -y  
2) The following command generates a package.json file in your project and asks you a ton of questions about your project so you can manual setup the values in your package.json: npm init. 

After that command finishes executing you should see a package.json file in your local project directory. If you see it there, you're good to go!

***

### How to Create an sfdx-project.json file

_**This step is only necessary if you are not using an SFDX project**_

When your lwc jest tests run they look to this file to determine the root directory (folder) for the code in your project as well as what API version that should be run. In your root folder (in old projects this is often "src") you need to create a new file named "sfdx-project.json" and within that file you need to add the following JSON:

```
{
  "packageDirectories": [{
    "path": "src",
    "default": true
  }],
  "namespace": "",
  "sfdcLoginUrl": "https://login.salesforce.com",
  "sourceApiVersion": "56.0"
}
```

Make sure to update the "path" with whatever the root directory of your project is, and make sure to update the "sourceApiVersion" with whatever the current highest API version is (as of the time of this writing the highest API version is 56.0). The namespace and sfdcLoginUrl are not relevant to just run your jest tests so don't worry about them. They are for other SFDX functionalities.

***

### Installing the LWC Jest Node Module  

After setting up your package.json file you will need to install the [sfdx-lwc-jest node module](https://github.com/salesforce/sfdx-lwc-jest) (basically you need to install the code that will actually enable you to test your lwc's). To do that, in the IDE that you have your project open in, open your console and type the following command:  

1) The following command installs the sfdx lwc jest node module local to your project as a [devDependency](https://docs.npmjs.com/cli/v8/configuring-npm/package-json#devdependencies) in your Package.json file: npm install @salesforce/sfdx-lwc-jest --save-dev 

After running the above command, two things should happen:  

1) You should see a new folder in your project (unless it existed previously for a different reason) named "node_modules" and within that folder you should see a sub-folder named "@salesforce" and a sub-folder within it named "sfdx-lwc-jest".  
2) You should also see that your package.json file was updated and the devDependencies section should have "@salesforce/sfdx-lwc-jest:[version number]" within it ([version number] would be replaced by an actual version number like 0.8.0 for example).  

If you see both of these things, congratulations, you have successfully installed Jest in your project and you're ready to start writing LWC 
Jest tests! 

***