## Requirements
* [npm](https://www.npmjs.com/) (latest version)
* [node.js](nodejs.org) (latest version)
* [Python](https://www.python.org/) (latest version)
* Web browser of your choice (Tested on Chrome)
## Instructions
To install the component locally, first clone the desired repository into a folder of your choice and run 
`npm install`. The component is started with the command `npm run start`. By default, it can be accessed on the `localhost:8080` domain.
#### Note on browser security
By default, the component pulls information from remote URL sources. This may be blocked by your browser's security policy, therefore you need to make sure that any CORS policy is disabled. [Tutorial for disabling CORS in Chrome](https://stackoverflow.com/questions/3102819/disable-same-origin-policy-in-chrome) 
#### Starting options
The component can be configured by various means. For more details, see [Starting options](Starting%20options.md) or [Local files](Local%20files.md).
## Troubleshooting
* If `npm install` does not work, try running `npm install --global --production windows-build-tools` beforehand.