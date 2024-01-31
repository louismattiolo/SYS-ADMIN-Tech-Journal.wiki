How to change Network Settings:

Go into bottom right hand corner click on network.
 Click on configure network.
 Then click change adapter settings.
 Then go click on network, then properties.
 Then type in the IP and DNS you want to use.  


***

Configuring Server Manager:

Open Server Manager
Top left corner, Manage -> Add roles and features

What this does is adds rules or features to the server and allows you to configure what the server is allowed to do and not allowed to do.



***


Configure Server to be Primary Domain controller


Click on flag in top right corner 
Click on promote this server to domain controller
Then during the setup click on add new forest and enter the Root domain name in this case it's " louis.local"
Enter a DSRM password. This password is used to recover the directory in case of error. 
Then install 

IMPORTANT NOTE:
Because we gave our environment a .local top level domain(TLD), an error is indicated during installation.  Valid top level domains are domains like .com, .gov, .edu, .net.  Because this is an internal domain, we will leave it as is.  


***

