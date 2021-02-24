*How to change the IP lease time
   * 1. Go on to wks01 and enter the console and type "ssh sebastian@dhcp01-sebastian"

   * 2. Enter the password for sebastian

  *  3. Type "sudo -i" then enter the password

   * 4. type "vi /etc/dhcp/dhcpd.conf"

   * 5. Use arrow keys to navigate to the bottom of the file and type "i"

   * 6. Enter "default-lease-time <time in seconds>;

              max-lease-time <time in seconds>;"
   * 7. Press esc and type "ZZ"

   * 8. Restart the server "systemctl stop dhcpd", then "systemctl start dhcpd", then "systemctl status dhcpd" and make sure that the system suscessfully restarted

   * 9. Then, go back to the cmd on wsk01 and type "ipconfig /release", then "ipconfig /renew"

   * 10. Type "ipconfig /all" and make sure that the "Lease obtained" and "Lease expires" equals the amount of time you entered for your seconds.