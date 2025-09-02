## Do the following

Two step exercise
* create a group named nautilus_admin_users on all app servers
* add user kano into nautilus_admin_users group on all app servers

`ssh tony@stapp01`
`groupadd nautilus_admin_users`
`useradd -s /bin/bash kano && echo "somepassword" | passwd --stdin kanos && chage -d 0 kano`
`usermod -G nautilus_admin_users kano`
