# Node.JS server wiki

## Requirements

- [NodeJS / NPM](https://nodejs.org/en/) to run the application and install the dependencies (see the full list below at "Dependencies").

## Getting started

1. Install Node.JS (See Requirements).
2. Navigate to the generated code's root folder : `~ cd [project-location]/src`

2. Rename the file `TEMPLATE_package.json` to `package.json` :
	
	For windows :

	`~ rename TEMPLATE_package.json package.json`
	
	For Mac/Linux :

	`~ mv TEMPLATE_package.json package.json`
	

3. Install the dependencies : `~ npm install`
3. Start the server : `~ node index.js`

## Dependencies (installed via `npm install`)

- [Body-parser](https://www.npmjs.com/package/body-parser), a Node.js body parsing middleware.
- [Ejs](https://www.npmjs.com/package/ejs) embedded JavaScript templates.
- [Express](https://www.npmjs.com/package/express), a fast and minimalist web framework for node.
- [Sqlite](https://www.npmjs.com/package/sqlite), a wrapper library that adds ES6 promises and SQL-based migrations API to [sqlite3](https://www.npmjs.com/package/sqlite3)*.
- [Bluebird](https://www.npmjs.com/package/bluebird) promise library.

*Sqlite3 : (Asynchronous, non-blocking SQLite3 bindings for Node.js.)