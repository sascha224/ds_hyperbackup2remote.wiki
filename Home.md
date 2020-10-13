Prerequisites: You will need to configure a working VPN connection AND a public key authenticated SSH connection from your target DiskStation (which is also your Hyper Backup target).

Short description (in German, because it's my native language :-) and I needed to write it quickly, English translation will follow later):
1. Hyper Backup Job anlegen
1. VPN-Verbindung anlegen
1. VPN-Verbindung testen (wichtig für Last Connection File)
1. im Script /volume1/script/pullbackupvpn.sh folgende Parameter setzen: -- VPN Connection --> Parameter conf_id, conf_name und proto aus /usr/syno/etc/synovpnclient/vpnc_last_connect -- sudo /usr/syno/bin/synovpnc connect --id=o<10stelligeID> -- Backup Job --> nur Nummer aus /usr/syno/etc/synobackup.conf --> [task_]
1. id_rsa und known_hosts kopieren nach /root/.ssh
1. `chmod 600 id_rsa`
1. Im Task Scheduler neuen Job anlegen -- Create --> Scheduled Task --> User-defined script -- General: User: root -- Task Settings: Run command -- bash /volume1/script/backup2remote/pullbackupvpn.sh
1. Fehlersuche: -- `tail -n 100 /var/log/messages`
1. Verbose Log im OpenVPN Config File aktivieren (erweitert die Ausgabe in /var/log/messages): -- `sudo vi /usr/syno/etc/synovpnclient/openvpn/client_o<10stelligeID>` --> verb 4 einfügen bzw. reaktivieren
1. Job als root testen -- `sudo -i -- /volume1/script/backup2remote/pullbackupvpn.sh`