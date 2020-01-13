## Heroku / Node.js

* Helps you build server-side apps - it's written in Javascript. 
* To use Heroku with Node.js, you would need to do the set-up. you can do that here: https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up
* You can install using homebrew since you already have that.
*  Example for creating a server: 
`var http = require("http");
http.createServer(function(request, response) {
  response.writeHead(200, {"Content-Type": "text/plain"});
  response.write("It's alive!");
  response.end();
}).listen(3000);`

(There are other steps you need to do in the terminal and it will be shown to you in class)

* In-depth site on how to deploy your blog to Heroku using Node.js: https://howtonode.org/deploy-blog-to-heroku
