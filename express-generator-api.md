express-generator is used to create default project template for the node js web projects

$ npm install express-generator -g
express projectName

But when we are going to create an APi project, we don't require view engine and it's related files. however, we can find api projects on internet using express-generator to create base template. Few developers delete these view engine files like view folder and some other, but still it left a deep linking in the project and create issue at later point.

We will be creating our API project using express-generator-api.

Install the the generator globally

npm install -g express-generator-api

express-api projectName

References:

https://www.npmjs.com/package/express-generator-api

https://expressjs.com/en/starter/generator.html






