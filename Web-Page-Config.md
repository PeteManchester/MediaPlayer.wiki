
The Config web page can be accessed using the following url  

http://<ip address>:<port>/MainPage.html  

Where 
<ip address> is the ip address of you MediaPlayer, or if you have name resolution set up you can use the host name. I use avahi-daemon on the raspi and Bonjour on my PCs to resolve the host names of my raspis.

<port> is the value of web_server_port you have configured in the app.properties file. If you use port 80 then you don't need to include that in the url   


![](http://i.imgur.com/bThoIDn.png)  