# NGINX

Connect Your Domain to Your Server
The first step requires the least number of steps.
You need 2 things:
- Access to your Domain Dashboard (GoDaddy, Namecheap, etc)
- The public IP address of your server machine
Then, you go to the DNS management in your Domain Dashboard and add an “A” record with the value set to your server’s IP address.
It will take you 2 minutes to do this!

### Running Your Web App of Choice
Now, onto the more exciting part.
It doesn’t matter what framework you use to run your web app locally — NextJS, ReactJS, Python Flask, Python Django, etc.
In all cases, you do the same thing. You run your web app on a given port in your machine.
In my case, that was running a NextJS app in port 3000.
You can do something as simple as: npm run start
And you will have your web app running on your local machine. You can access it from within your WiFi network, but not from outside.

### Installing Nginx Web Server
To serve your web app to public internet users, you need to use a web server. Then, you have to proxy the incoming web server request to your locally running app.
Let me explain.
First, let’s install Nginx on your server.
```<bash>
sudo apt update
sudo apt install nginx
```
Once successfully installed, you will find the relevant Nginx config files below:
```<bash>
/etc/nginx
```
With a working Nginx, any request coming to your server’s port 80 (by default) will be served by a static Nginx HTML page.
Next, we will replace this static page with your locally running web app.

Configuring Nginx
The default Nginx configuration is housed in the directory:
```<bash>
/etc/nginx/sites-available/default
```
As the first step, we will delete the default config, and create our custom config in a file called myserver.config.
Here’s the sequence of commands:
```<bash>
sudo unlink/etc/nginx/sites-available/default
rm/etc/nginx/sites-enabled/default
cd/etc/nginx/sites-available
touchmyserver.config
```
What are we doing?
1. Unlinking the default config
2. Deleting the mirrored version of the default config
3. Creating our custom config file called myserver (will be populated soon)
    
Proxying Requests to Your Web App
Then, write the following Nginx config inside your newly created myserver.config file.

server{
server_name irtizahafiz.com;
location / {
proxy_set_header Host $host;
proxy_pass http://127.0.0.1:3000;}}

This will do the following:
1. Accepts requests coming to the domain irtizahafiz.com
2. Proxies the request to the machine’s port 3000 (whatever port your web app is running on)
3. Returns to the user response from your web app

Finally, Restart Nginx
Once all the steps are complete, restart Nginx:
sudo systemctl restart nginx
Now, any HTTP request coming to irtizahafiz.com will be routed and served by your locally running web application.

### Works…But Not Through HTTPS
If you have been following closely, you will see that we haven’t talked about the SSL certificate yet.
Also, if you go to your linked website — irtizahafiz.com in my case — you will see that it’s being served through HTTP, not HTTPS.
Some browsers, such as Safari, might even refuse to show you the web page because of security concerns.
Let’s fix that.
### Getting A Free SSL Certificate
I was always under the impression that you have to pay for SSL certificates.
It didn’t help that all the domain management websites — GoDaddy, Namecheap — even try to sell you SSL certificates for $8/month, $10/month, etc.
When you are hosting your web app on your machine, you can instead get SSL certificates for FREE!
There’s a brilliantly written blog post by Certbot that you can follow to get a free automatically renewing SSL certificate for your domain.
Please check out the linked blog post, but to make it easy to follow along, I will list the sequence of bash commands below:
```<bash>
sudo snap install - classic certbot
sudo ln-s /snap/bin/certbot /usr/bin/certbot
sudo certbot - nginx
```
Certbot will make some changes to your Nginx config file — in our tutorial the myserver.config file that we created.
It essentially creates some private keys, stores them in your Keychain, and then links them to your domain.
Now, your traffic will be served from a secured port 443 rather than the default port 80.