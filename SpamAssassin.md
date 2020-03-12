
=SpamAssassin on cPanel=
Disable forwarding for DNSBL queries for SpamAssassin
Needs more testing!
<nowiki>
 sed -i.preSAfix.bak -e '1iinclude "/etc/named.disable.DNSBL.fwding.conf"; \' /etc/named.conf
touch /etc/named.disable.DNSBL.fwding.conf && chown named: /etc/named.disable.DNSBL.fwding.conf
 cat <<EOF >> /etc/named.disable.DNSBL.fwding.conf 
view "DNSBL zones" { 
//Disable forwarding for DNSBL queries for SpamAssassin 
// 
//http://wiki.apache.org/spamassassin/CachingNameserver 
//
//If you have a large ISP or are using large public DNS provider(s) 
//it is recommended you not forward mail-related DNS traffic through 
//their DNS servers (though non-mail DNS traffic from your site shouldn't 
//have problems.) With bind, this means not having any "forwarders" listed. 
//Or, at a minimum, you could create exemptions by 
//defining empty forwarders for DNSBL zones, like this:
       zone "multi.uribl.com" {
              type forward;
              forward first;
              forwarders {}; 
       }; 
       zone "dnsbl.sorbs.net" {
              type forward;
              forward first;
              forwarders {}; 
       }; 
       zone "combined.njabl.org" {
              type forward;
              forward first;
              forwarders {}; 
       }; 
       zone "activationcode.r.mail-abuse.com" {
              type forward;
              forward first;
              forwarders {}; 
       }; 
       zone "nonconfirm.mail-abuse.com" {
              type forward;
              forward first;
              forwarders {}; 
       }; 
       zone "iadb.isipp.com" { 
              type forward;
              forward first;
              forwarders {}; 
       }; 
       zone "bl.spamcop.net" { 
              type forward;
              forward first;
              forwarders {};
       }; 
       zone "fulldom.rfc-ignorant.org" { 
              type forward;
              forward first;
              forwarders {}; 
       }; 
       zone "list.dnswl.org" { 
              type forward; 
              forward first; 
              forwarders {}; 
       }; 
       zone "blackholes.mail-abuse.org" { 
              type forward; 
              forward first;
              forwarders {}; 
       }; 
       zone "bl.score.senderscore.com" { 
              type forward; 
              forward first; 
              forwarders {}; 
       }; 
       zone "zen.spamhaus.org" { 
              type forward; 
              forward first; 
              forwarders {}; 
       }; 
}; 
EOF
service named restart

</nowiki>
====SA-learn script====
stolen modified from jpurkis
 enable Bayes in the user_conf
 use_bayes 1
 bayes_auto_learn 1
 bayes_min_ham_num 50
 bayes_min_spam_num 50


su to the cPanel user in question and add a cronjob to run the following script, (placed where the cPanel user can access it).
 #!/bin/bash 
 #Find and learn spam 
 find /home/$user/mail/ -type d -name ".Junk" -exec /usr/local/cpanel/3rdparty/bin/sa-learn --no-sync --spam {}/{cur,new}/ \; 
 #Find and learn ham
 find /home/$user/mail/ -type d -name ".non-spam" -exec /usr/local/cpanel/3rdparty/bin/sa-learn --no-sync --ham {}/{cur,new}/ \; 
 #sync /usr/local/cpanel/3rdparty/bin/sa-learn --sync 
 #clean out learned spam for i in $(find /home/$user/mail/ -type d -name ".Junk" ); do rm -f $i/{cur,new}/* ; done 
 #remove week old spam 
 for i in $(find /home/$user/mail/ -type d -name ".spam") ; do find $i/{cur,new}/ -type f -mtime +7 -exec rm -f \; ; done

