# Installation
The SouthfaceEquityEvaluator utilized Laravel's [Homestead](https://laravel.com/docs/7.x/homestead) development environment. Homestead includes a LEMP stack with Node, composer, and a host of other great dev software. Below you'll find all the steps for getting the project up and running!

### 1. Prepping your server
Laravel projects work best on a dedicated server. You'll need to either create or purchase one, along with a domain, in order to deploy the project. One you have your server ready to go, you should install a LEMP or LAMP stack. The choice is completely up to you and there's no right or wrong answer. As mentioned above, we used LEMP since Homestead came prepackaged with it. 

### 2. Configure your SSH setup
You'll be using git and Artisan commands to manage and deploy your project. To do this, you'll need to SSH into the machine. This keeps things secure and allows for multiple team members to safely access the project. We won't go into detail about how to set up SSH here, but if you need help Digital Ocean wrote [a great article](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04) on getting everything setup.

### 3. Installing dependencies
