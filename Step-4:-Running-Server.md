In order to run the server, you will need to login with the username and password provided to you by the school. You should be using a 'Virtual Machine' type of server as Dr. Sun likes to call it. Such a server will allow sudo privileges. If outside of school network, you will need to download and run a VPN(virtual private network) for security reasons just so you can access the server from your computer/phone, which Sun will talk about.

1. Once logged in, make `CustomBot` your command directory by typing in `cd` linux statements until you arrive at your CustomBot folder. Then in there run `python3 app.py`.

2. Open a new terminal and repeat the login process. This time you will make `react-app` your command directory by finding it with `cd` commands like before. You will then just type in `npm start`. The bot should then be up on the website http://ecst-csproj2.calstatela.edu:4288

We had to use port 4288 instead of a more typical port like 88 or so because our server is a virtual machine. Talk to Sun if you're running into any port issues when trying to set up the website and python app.py server.