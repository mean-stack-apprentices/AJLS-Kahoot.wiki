Steps on how to setup and run the project
* IN VSCode, Clone this repository on your local machine : git@github.com:mean-stack-apprentices/AJLS-Kahoot.git
* create .env file
* add MONGO_URI = http:mongodb://localhost:27017/nameOfDatabse
* add ACCESS_TOKEN_SECRET = 123hfjd(any random string)
* to generate secure random token in node.js, these are the steps:-
  1. In server.ts, `import crypto from 'crypto'` 
  2. Add function, 
     `crypto.randomBytes(48, function(err: Error | null , buffer: Buffer) {
          var token = buffer.toString('hex');
          console.log(token);
      });`
      


