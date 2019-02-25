## Global Dependencies
- Node 8.11.1 / Npm 5.6.0
- Serverless 1.37.1

# Notes
All instructions should be done inside server folder

## Install project
1. ```npm i```
2. ```npm run build```
3. Run ```rethinkdb```in order to start the database
4. Run ```node db.migration.js``` to create the demo database
5. Rename secrets.json.example to secrets.json and change its jwtSecret value if needed

## Development server
Run ```npm start``` for a continuous build (only if changes are gonna be made)
Run ```serverless offline start``` to run a local lambda dev server (It listens to build changes)

As optional, the port can be changed using: ```serverless offline start --port 3001```. Check Client setup instructions to change the default port there too.