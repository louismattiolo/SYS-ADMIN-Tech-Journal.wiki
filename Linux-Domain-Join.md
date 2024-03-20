Having Linux in Windows Active Directory Domain is extremely useful and can be done with just a few simple steps 

<br>
<br>

Step 1
* Install the required packages to join the AD `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`

Step 2
* Join AD. `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local` So for example mine would be `user=louis-adm@louis.local louis.local `

Step 3
* Use `realm list` to verify that you are in the AD.


You can verify that the server was added in AD by going to the domain controller and opening Active Directory Users and Computers. The new computer should be under Computers.