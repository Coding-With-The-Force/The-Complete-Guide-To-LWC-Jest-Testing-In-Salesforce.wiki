# How to setup your Salesforce project to work with Jest

### Folder Structure Necessary for Jest  
Many people are under the impression that you require an SFDX project style folder structure for Jest to run. This is not the case. You just need to make sure a Package.json file has been generated in your local Salesforce project on your local machine and it has all the correct dependencies. We will discuss both the SFDX and old file structure below as well as how to create a Package.json file.

### How to Create a Package.json File
You must first have Node.js and NPM installed. If you have yet to do that, I have a <a href="https://github.com/Coding-With-The-Force/Salesforce-LWC-Jest-Testing-Guide/wiki/2)-How-to-install-Node.js-and-NPM-(Node-Package-Manager)" target="_blank">full guide here</a>.  

If you are working in a non-SFDX project or in an SFDX project that has deleted its package.json file, you will need to generate a new one. To generate a new file, open up the console in your IDE of choice (IntelliJ or VSCode for example) and run one of the following commands in the console (either option you choose will generate the correct file):  

1) The following command generates a package.json file in your project with sensible defaults for your package.json based on the contents of your project: npm init -y  
2) The following command generates a package.json file in your project and asks you a ton of questions about your project so you can manual setup the values in your package.json: npm init. 

After that command finishes executing you should see a package.json file in your local project directory. If you see it there, you're good to go!

***

### Installing the LWC Jest Node Module  

After setting up your package.json file you will need to install the [sfdx-lwc-jest node module](https://github.com/salesforce/sfdx-lwc-jest) 

***