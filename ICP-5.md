**# Node Red**

### Pre-requisites 
* Need to download and install Node js.
* Node red package has to installed using node package manager with command "npm install -g --unsafe-perm node-red".
* For enabling the twitter node we need to install a node package using command "npm install node-red-node-twitter".
* To post a tweet in Twitter using node-red we need to have a twitter developer account. After creating the developer account we need to create a app and Api keys and session keys has to be given in Twitter node to get the access to your twitter account.
* For getting the email node in node red we need to install a npm package using command "npm install node-red-node-email".
* To send a email we need to give the credentials in email node and also enable the less secure app in gmail account inorder to allow the email from a less secure app.
* Need to signup in openWeather site to get the Api Key which is needed to get the weather details from the openweather api.

[Youtube Video Link](https://youtu.be/sleOAiV9Cis)

### Flow

* After deploying the created flow we need to trigger the flow then a http request will make a http request to openweather and get the weather details and send it to the function as a input.
* In the function by using the payload from the http request we are forming the statement to send as a email and to post a tweet.

### Screenshots

![](https://github.com/sm3mb/IOT/blob/master/ICP-5/Documentation/Flow.png)

The above screenshots shows the complete flow of the program.

![](https://github.com/sm3mb/IOT/blob/master/ICP-5/Documentation/http%20request.png)

The above is the http request to fetch the data from openweather.

![](https://github.com/sm3mb/IOT/blob/master/ICP-5/Documentation/function.png)

The above is the function that create the statement from the response of http request

![](https://github.com/sm3mb/IOT/blob/master/ICP-5/Documentation/mail.png)

The above is the mail configuration

![](https://github.com/sm3mb/IOT/blob/master/ICP-5/Documentation/twitter.png)

The above is the configuration of twitter node with the necessary keys.

![](https://github.com/sm3mb/IOT/blob/master/ICP-5/Documentation/tweet.png)

![](https://github.com/sm3mb/IOT/blob/master/ICP-5/Documentation/mail%20body.png)

The above is the results in twitter and gmail accounts.

### Teammates Github Links

[Rajashekar Reddy Vemula](https://github.com/vemula1802/IOT-Robotic-Programming/tree/master/ICP-5)
[Karishma Yallanki ](https://github.com/karishma78/Iot-robotic-programming/tree/master/icp5)
[Keesari Shravyala](https://github.com/Shravyala/IOT-Robotic-Programming/tree/master/ICP-5)
[Sarath Manikonda](https://github.com/sm3mb/IOT/tree/master/ICP-5)