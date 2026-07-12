# CIsco Packet Tracer SOHO VLANs with Firewall configuration

# Brief
Using Cisco Packet Tracer to set up a small Office environment with VLAN segmentation, firewall, ISP connection and troubleshooting steps taken. This showed how easy it is to mis-type and create configuration issues, as well as some of the common commands needed to see connection status. I learned how to create vlans and why encapsulating is important for the single connection to the switch to ensure data is correctly sorted within the ethernet frame. Along with troubleshooting steps for mistypes and issues with connections

# Steps taken

Created a simple topology connecting 6 PCs with straight through copper cable connections to the switch, then to the office router, firewall and then ISP router.
<img width="1073" height="552" alt="Screenshot 2026-07-12 095339" src="https://github.com/user-attachments/assets/8e320767-454f-4b3c-961c-5c20527b0bed" />

Using Office switch CLI created VLAN 10 ADMIN and VLAN 20 SALES, enabling trunking with connection to router followed by encapsulation, DHCP and DNS configuration.
<img width="1206" height="794" alt="Screenshot 2026-07-12 095718" src="https://github.com/user-attachments/assets/70285674-713d-47ff-ba7e-140ad36a6578" />
<img width="1891" height="952" alt="Screenshot 2026-07-12 102213" src="https://github.com/user-attachments/assets/0e8e7f0d-c14b-42e7-84f5-b3d19c1dc0cf" />
<img width="1160" height="574" alt="Screenshot 2026-07-12 100839" src="https://github.com/user-attachments/assets/2ac587b5-53ff-4ffc-a5f9-00fd714cb7cf" />
<img width="1896" height="946" alt="Screenshot 2026-07-12 102428" src="https://github.com/user-attachments/assets/9421a2f6-8f26-401e-882a-2bc7d5682146" />

Once complete IP configuration was tested with each PC by going to the desktop IP configuration, selecting DHCP and checking for correct IP designation
<img width="1183" height="718" alt="Screenshot 2026-07-12 102614" src="https://github.com/user-attachments/assets/ad0252ec-34c5-4aaa-9c48-db64a77d9c7b" />
<img width="1203" height="729" alt="Screenshot 2026-07-12 102602" src="https://github.com/user-attachments/assets/f569acb7-f1de-4d5a-8edd-f0877839718c" />
<img width="1180" height="712" alt="Screenshot 2026-07-12 102549" src="https://github.com/user-attachments/assets/4a7d720c-17fa-401e-994e-c02ff4d5c52f" />

Troubleshooting steps take due to SALES VLAN with no IP, DHCP or DNS.
<img width="1206" height="707" alt="Screenshot 2026-07-12 103440" src="https://github.com/user-attachments/assets/0063050d-2bfe-47ad-8839-854f1892bdcc" />

Using CMD from SALES PC it showed no connections going through for any IP addressing set within switch
<img width="1200" height="712" alt="Screenshot 2026-07-12 103615" src="https://github.com/user-attachments/assets/5193f5a1-1299-48bb-9668-87027fd4f788" />

After reviewing Switch CLI entered commands, a mis type was found setting the incorrect IP address for VLAN 20 DHCP address pool. once reconfigured connection was established
<img width="1204" height="706" alt="Screenshot 2026-07-12 103507" src="https://github.com/user-attachments/assets/976bdb6d-79b1-4309-b87f-e94901dc8d04" />
<img width="1204" height="702" alt="Screenshot 2026-07-12 103451" src="https://github.com/user-attachments/assets/3db6c0c7-465b-43fa-a50b-e796686a75c0" />
<img width="1207" height="709" alt="Screenshot 2026-07-12 103430" src="https://github.com/user-attachments/assets/ab25c5b5-105c-413d-ac4c-ae9a6e7ac66b" />

Firewall configuration requiring to set static IP addressing for Office Router and ISP Router connections.
<img width="1203" height="744" alt="Screenshot 2026-07-12 104249" src="https://github.com/user-attachments/assets/aa8f36e6-545c-4f50-ae89-6eb24bee756b" />
<img width="1205" height="742" alt="Screenshot 2026-07-12 104442" src="https://github.com/user-attachments/assets/e16a4630-e4ef-4eba-ac6d-f765b1b12d6f" />

Troubleshooting connection issues between Office Router, Firewall and ISP Router.
Checking established connections both VLANs and router physical connections and IP addressing. Checking previous commands showed 1 incorrect entry for IP addressing, as well as configuration missed on ISP router for IP addressing. Once corrected all connections were verified and network segementation correctly implemented.
<img width="1197" height="178" alt="Screenshot 2026-07-12 104558" src="https://github.com/user-attachments/assets/7b0645b9-30ba-41a8-8259-d4d9329582d0" />
<img width="1190" height="712" alt="Screenshot 2026-07-12 110841" src="https://github.com/user-attachments/assets/7dd4a20b-1dd6-49eb-ab66-ab9ed9829cc9" />
<img width="1199" height="555" alt="Screenshot 2026-07-12 111134" src="https://github.com/user-attachments/assets/21efcf12-dc3a-4897-bf82-90ba5359a785" />


This was very valuable exercise to use own critical thinking to find solutions, and checking previous work instead of scrapping whole systems to start a fresh.
