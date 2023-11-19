Plex LXC Installation
Login to Proxmox and select your Proxmox server in the left pane.
Click on Shell in the middle pane.
Enter the following command to start the Plex LXC install via the tteck script. Press Enter on Yes.
bash -c "$(wget -qLO - https://github.com/tteck/Proxmox/raw/main/ct/plex.sh)"
 
4. Select Advanced.

 
5. Select 22.04 Jammy.


 
6. Change CONTAINER TYPE to Privileged.

 
7. Enter a complex password.
8. Accept the container ID.
9. Set the Hostname.
10. Change the Disk Size as needed. Note: I’d go for 16GB minimum.
11. Change Core Count as needed. Note: I’d recommend starting with 2-4 cores.
12. Change RAM as needed. Note: Plex is light on memory usage, so even 1024MB should be plenty.
13. Leave the Bridge.
14. Optionally set a static IP (e.g. 192.168.10.45/24). Note: Strongly recommended to use static IP.
15. Set a Gateway IP.
16. Don’t disable IPv6 (unless you need to).
17. Leave MTU Size.
18. Set DNS Search Domain (if needed).
19. Set a DNS server IP.
20. Leave the MAC address blank.
21. Leave the VLAN.
22. Enable Root SSH access.


23. Don’t enable verbose mode.
24. Press enter on Yes, Create Plex LXC.
25. Select your storage by using the arrow keys, then press space to select, and tab to OK.
26. Again, select the storage you want to use.
27. Wait for the OS to download and update. Make take a few minutes. DO NOT do ANYTHING in the Proxmox console during the install. Wait for the Plex should be reachable message. 

 
Note: tteck’s Plex LXC installer downloads and installs a number of libraries needed for hardware GPU acceleration. So you might see other guides on the internet that manually install several packages. Those steps can be skipped with his Plex LXC script.