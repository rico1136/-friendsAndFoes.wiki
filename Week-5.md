# Week 5

## Linters
Starting from this week I tried to start using linters and try to edit their config. 
For this project I will use eslint cause this is the most used one for node.js. Also I need to learn eslint to fully understand the config.

### Eslint
I configured eslint by installing it in the dev:  
`Npm install eslint --save-dev eslint`  

Then I created the config file:  
`$ ./node_modules/.bin/eslint --init`  

Then I added it to my nodemon script in package.json to let it run everytime I changed something in my code.  
From:  
`nodemon server.js`  

To:  
`nodemon ./node_modules/.bin/eslint server.js && server.js`
