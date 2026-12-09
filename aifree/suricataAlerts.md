>> 11/12/26 around 4pm



Context: My HTB academy training and API development have had me working with web requests a ton lately. I thought about how Steam triggers a P1 alert on Suricata, and how I'm working with requests and headers so much. So I want to understand it better. Also, I have an API that doesn't do much, it would be kinda neat to have a "Dashboard jumpscare" endpoint lol.



Ok so here is plan. I am going to use tcpdump to grab the packets on the monitor, fire up steam and confirm the P1 alert triggers. Then I'll kill the tcp dump and move the pcap save file to my Windows box and look at it with Wireshark. When I find the Steam agent, I will figure out why it triggers an alert on Suricata, then do my best to recreate those conditions using curl, python, or something. Once I have the ability to fire alerts like that, I'll attach it to my API so that I can call it remotely to trigger an alert. Idrk, it's not too useful, but it's a good chance to learn lol.



https://www.tcpdump.org/manpages/tcpdump.1.html

flags: -i int, -n no name res, -s 0, capture full packets, -w save to pcap

int: enxa0cec86b27bc

name: findsteam.pcap



Ok so I see on my dashboard it instantly flagged red, so I stopped the capture. It ran for just a few seconds and got 1634 packets :( Anyway, time to hunt >:)



================================



Wireshark had a suggestion for "steam\_ihs\_discovery" when I typed "steam" into the filter. It populated nothing lol. Since I know it is an http-agent, I'll look for HTTP. Bingo! Found some other weird stuff to look into, but the Steam agent was no 1334 and it's response was 1335! The agent appears to reach out to steamconnecttest.com at 23.209.84.31. Connecting to that site in a browser just says "success", nothing else, not even JS or anything.



So this sets off the alert



GET /204 HTTP/1.1

Cache-Control: no-cache

Host: steamconnecttest.com

Accept: text/html,\*/\*;q=0.9

accept-encoding: gzip,identity,\*;q=0

accept-charset: ISO-8859-1,utf-8,\*;q=0.7

user-agent: Valve/Steam HTTP Client 1.0



And this is the info my dashboard reports:



&#x20; Signature                    ET USER\_AGENTS Steam HTTP Client User-Agent

&#x20; SID                          2028651

&#x20; Priority                     1

&#x20; Internal host                X.X.X.X

&#x20; Occurrences (this session)   1

&#x20; Distinct peers               1

&#x20; Latest event                 2026-11-12 16:44:49

&#x20; Classification               Potential Corporate Privacy Violation

&#x20; Protocol (last)              TCP



================================



Google search: "suricata SID 2028651"



Ok so I found some really good stuff here. In an archived Suricata repo, emerging-user\_agents.rules, line 471 (thank God for CTRL+F lol), that SID triggers an informational alert for a hard-coded string, "Valve/Steam HTTP Client" in the packet files. I also see the "depth:23" and there are 23 characters in that string, maybe it is looking for an exact match then? Also, looking at the flow, it looks for any local device that reaches out to an external IP. This alert in the file is surrounded by so many other alerts, things like CASPER/Mirai, AnyDesk RDP, cryptocurrencies, and even something called "KtulhuBrowser" which neither I nor the internet have apparently ever heard of. Literally the only links matching are for Suricata rules. Lmao. Anyway, here I go getting sidetracked. Moving on.



https://github.com/lcpdn/docs-suricata/blob/master/emerging-user\_agents.rules -

alert http $HOME\_NET any -> $EXTERNAL\_NET any (msg:"ET USER\_AGENTS Steam HTTP Client User-Agent"; flow:established,to\_server; content:"Valve/Steam HTTP Client"; http\_user\_agent; depth:23; threshold: type limit, track by\_src, count 1, seconds 300; metadata: former\_category USER\_AGENTS; classtype:policy-violation; sid:2028651; rev:2; metadata:affected\_product Windows\_XP\_Vista\_7\_8\_10\_Server\_32\_64\_Bit, attack\_target Client\_Endpoint, deployment Perimeter, signature\_severity Informational, created\_at 2019\_10\_07, updated\_at 2019\_10\_16;)







I wonder if I could use some of these rules to trigger an alert. Can I just send out the user agent in a header? OH OK so no, I see the line "flow:established,to\_server;" and from the Suricata forums, according to IDSTower, "a successful attack (and detection of it) dose indeed require the connection flow to be established (3WHS)". I did see this behavior in the Steam test, their test domain did respond.

https://forum.suricata.io/t/performance-highly-dependent-on-flow-established/1495/3



================================



They also talked about flags in the Suricata forums, how the established flag is required. Looking back at the pcap, I see the whole conversation, and I'm using snipping tool's copy as table, and Excel, to fix and paste it here. FIngers crossed. Ok it wasn't too terrible, I hope the formatting survives notepad lol. I see the SYN, SYN ACK, and ACK, then the data exchanged. This means that in order to create these alerts, I need the connection to fully establish. Luckily, my homelab is behind a firewall on my apartment's network. I have seen that things like Spotify don't find eachother since the TV isn't on my lab network. I could try and set up a server on my apartment network that blindly accepts any connections (great idea I know). That would pass through the router/firewall, which means my Suricata would see it. Let me see if a server like that exists already.



No.	Time		Source		Destination	Protocol  Length  Info

1327	5.67835		X.X.X.X		23.209.84.31	TCP	  66 	  1476 + 80 \[SYN] Seq=0 Win=65535 Len=0 MSS=1460 WS=256 SACK\_PERM

1332	5.694404	23.209.84.31	X.X.X.X		TCP	  66 	  80 + 1476 \[SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1360 SACK\_PERM WS=128

1333	5.694568	X.X.X.X		23.209.84.31	TCP	  60 	  1476 + 80 \[ACK] Seq=1 Ack=1 Win=65280 Len=0

1334	5.700198	X.X.X.X		23.209.84.31	HTTP	  278 	  GET /204 HTTP/1.1

1335	5.717945	23.209.84.31	X.X.X.X		HTTP	  445 	  HTTP/1.1 204 No Content

1336	5.763462	X.X.X.X		23.209.84.31	TCP	  60 	  1476 + 80 \[ACK] Seq=225 Ack=392 Win=65024 Len=0







StackOverflow has an article about using a python server that allows any client to connect. That got me thinking, since I just did the Web Requests module in my HTB Acacdemy (literally a few hours ago), can I use cURL to connect, and set the custom header? I'm going to try that out, KISS. I'm including the link since it was my inspiration, I didn't even click on it. The description talks about "regardless of location" so I know that isn't what I'm looking for.

https://stackoverflow.com/questions/63908328/setting-up-a-server-that-allows-any-client-to-connect



Yeap the firewall is causing some issues. I'm trying to figure out how to let the traffic through. I opened port 1337 on my firewall, knowing I am still behind some firewall that my apartment or ISP has. Opening the port isn't working, I might try port forwarding.



================================



>> 11/13/26



Ok so the port is open. Windows crashed last night so I'm catching back up to where I was lol. I can ping from my apartment wifi to my device in the lab, but not back out. Running "arp -a" on both machines shows the other. Curl does not work. The python server is serving on an IPv6 address, but allegedly "In most cases, binding to an IPv6 address will enable dual-stack IP mode, letting you connect to the server through both IPv4 and IPv6 addresses.". Oh wait, nevermind. I reconnected the eth cable. Looking at the arp from inside the lab, the laptop showed up with the lab address, not the wireless address. I'll use my ipad for managing the firewall then. I'm looking at static routes on the OpenWRT docs page, but I'm not sure how to route 192.168.8.0/24 to 100.72.0.1/13 (thanks for the netmask IBM). There are 4 options: Interface, target, IPv4 Netmask, IPv4 Gateway. I'm able to curl websites like google. I wonder if I can curl google.com with the custom header and fire the alert? Let me try that, then come back to Luci. HOLY SHIT IT WORKED. I can abandon this rabbithole, and reharden my firewall lol.

https://realpython.com/python-http-server/

https://openwrt.org/docs/guide-user/network/routing/routes\_configuration

https://www.ibm.com/docs/en/qsip/7.4.0?topic=hierarchy-acceptable-cidr-values



> python3 -m http.server 1337

Serving HTTP on :: port 1337 (http://\[::]:1337/) ...



================================



Ok so Suricata doesn't care at all about what server, URL, etc. you connect to. If it sees "Valve/Steam HTTP Client" in the headers, it throws an alert! I saw in the Suricata rule that there was a timeout of 5 minutes so that it doesn't throw a ton of alerts. I wonder if I can use multiple headers in the same curl and get more than one alert? The below curl instantly triggers a P1 on the daskboard.

https://curl.se/docs/manpage.html

https://stackoverflow.com/questions/10079707/https-connection-using-curl-from-command-line

https://stackoverflow.com/questions/4212503/how-can-i-set-the-request-header-for-curl



curl -X GET -H "user-agent: Valve/Steam HTTP Client" -f http://www.google.com

curl -X GET -H "user-agent: Valve/Steam HTTP Client" -f http://www.ebay.com



================================



I haven't been able to get anything at all to fire. I'm going to check the rules and see what I have installed for my Suricata, check what version I have, and see if there are other rules I can break. Default location is /etc/suricata. It exists and has /rules/ but I don't see the emerging user agents. I should've looked at these rules first lol. Ok so here's a fun bit. I can use grep and find "rules" in /etc/suricata, but "steam" is returning nothing :).

https://forum.suricata.io/t/how-to-get-list-of-all-enabled-suricata-rules/2936/3

https://docs.suricata.io/en/latest/quickstart.html

https://stackoverflow.com/questions/16956810/find-all-files-containing-a-specific-text-string-on-linux

https://ss64.com/bash/grep.html



grep -R 'rules' /etc/suricata >> This has hundreds of matches

grep -R 'steam' /etc/suricata >> This returns nothing

find / -d -name "suricata"



================================



Using find I found /var/lib/suricata/rules with suricata.rules, a 44MB file it has many rules for Steam. SID 2028651 is on line 59430. I'm a bit overstimulated by the wall of text and I can't follow each line, so I'll pick a few to look at.



alert http $HOME\_NET any -> $EXTERNAL\_NET any (msg:"ET USER\_AGENTS Suspicious User-Agent (API-Guide test program) Used by Several trojans"; flow:established,to\_server; http.user\_agent; content:"API-Guide test program"; startswith; nocase; endswith; classtype:trojan-activity; sid:2007826; rev:10; metadata:affected\_product Any, attack\_target Client\_Endpoint, created\_at 2010\_07\_30, deployment Perimeter, confidence High, signature\_severity Major, tag User\_Agent, updated\_at 2024\_04\_13;)

Requirements: flow is established, http user agent (needed?)



alert http $HOME\_NET any -> $EXTERNAL\_NET any (msg:"ET USER\_AGENTS Win32/Feebs.kw Worm User-Agent Detected"; flow:established,to\_server; http.user\_agent; content:"Mozilla/4.7 \[en] (WinNT"; startswith; fast\_pattern; classtype:trojan-activity; sid:2007767; rev:10; metadata:created\_at 2010\_07\_30, confidence High, signature\_severity Major, updated\_at 2024\_04\_13;)



================================



Ok so I missed a P2 on the dashboard for DxD, SID 2029232 for a suspicious UA. Reqbin taught me to use -A to establish the user agent, instead of doing it through -H for a header. It seems to work a bit better.

https://reqbin.com/req/c-ekublyqq/curl-user-agent



alert http $HOME\_NET any -> $EXTERNAL\_NET any (msg:"ET USER\_AGENTS Observed Suspicious UA (DxD)"; flow:established,to\_server; http.user\_agent; bsize:3; content:"DxD"; fast\_pattern; classtype:bad-unknown; sid:2029232; rev:1; metadata:attack\_target Client\_Endpoint, created\_at 2020\_01\_06, deployment Perimeter, performance\_impact Low, confidence High, signature\_severity Minor, tag Description\_Generated\_By\_Proofpoint\_Nexus, updated\_at 2020\_01\_06;)



Here is my history with DxD as the agent, I'm trying to find which one worked. It was P2, not P1, which is likely why I missed it.

curl -X GET -H "DxD" -k https://www.facebook.com

curl -X GET -A "DxD" -f https://www.amazon.com

curl -X GET -A "DxD" -f https://www.google.com

curl -X GET -A "DxD" -k https://www.google.com

curl -X GET -H "DxD" -k https://www.google.com

curl -X GET -H "user-agent: DxD" -f http://www.ebay.com

curl -X GET -H "DxD" -k https://www.facebook.com



None of those worked, weird. Anyway I started with a fresh curl and got it to trigger a P2 alert instantly. I like using ebay because it only returns one line, curl gives a 403 error. The other sites give a bunch of stuff and I have to clear the screen. Using -A for the agent, then adding "http.user\_agent" as a header is required, it won't work without it. I also noticed some used -f and -k, something about following redirects and secure connections, so I just grouped them together and it worked first try lol.



curl -A "DxD" -H "http.user\_agent" -fk http://www.ebay.com



================================



Jumping back to try the previous Win32/Feebs worm example with my new knowledge. It isn't flagging, I'll keep trying other rules and see if I pick up any more as I go.



curl -A "Mozilla/4.7 \[en] (WinNT" -H "http.user\_agent" -fk http://www.ebay.com



================================



Haha, here is a perfect one if I can get it ...working... lol. Yup, I got it! Second try. Weirdly, I didn't listen to the pattern, which would've had "WORKED" as the agent would work, so first I tried just adding that to the header. The second time I did what doesn't make sense (to me at least) and made "WORKED" the agent, and well, it worked lol.



alert http $HOME\_NET any -> $EXTERNAL\_NET any (msg:"ET USER\_AGENTS Suspicious User-Agent Fragment (WORKED)"; flow:established,to\_server; http.user\_agent; content:"WORKED"; classtype:trojan-activity; sid:2012909; rev:4; metadata:affected\_product Any, attack\_target Client\_Endpoint, created\_at 2011\_05\_31, deployment Perimeter, confidence High, signature\_severity Major, tag User\_Agent, updated\_at 2020\_04\_20;)



curl -A "http.user\_agent" -H "WORKED" -fk http://www.ebay.com >> Nothing here.

curl -H "http.user\_agent" -A "WORKED" -fk http://www.ebay.com >> This one triggered a P1



================================



This one looks like it would scare someone watching a dashboard. The message says "Likely Malware" so let's try and get that one going. GOT IT!!! Third time is a charm! I tried the content and http.user\_agent trick both ways and it didn't alert, so on a slim shot I added "Mac" as another header, with things like "Safari" "MacOS" or something that would indicate a Mac host. "Mac" as another header was the lucky try!



alert http $HOME\_NET any -> $EXTERNAL\_NET any (msg:"ET USER\_AGENTS MacShield User-Agent Likely Malware"; flow:established,to\_server; http.user\_agent; content:"MacShield"; startswith; reference:url,blog.spiderlabs.com/2011/06/analysis-and-evolution-of-macdefender-os-x-fake-av-scareware.html; classtype:trojan-activity; sid:2012959; rev:5; metadata:created\_at 2011\_06\_09, confidence High, signature\_severity Major, updated\_at 2020\_08\_13;)



curl -A "http.user\_agent" -H "MacShield" -fk http://www.ebay.com

curl -H "http.user\_agent" -A "MacShield" -fk http://www.ebay.com

curl -H "http.user\_agent" -A "MacShield" -H "Mac" -fk http://www.ebay.com



================================



I see a rule here for MSF, that would be another real scare!



alert http $HOME\_NET any -> $EXTERNAL\_NET any (msg:"ET USER\_AGENTS MSF Meterpreter Default User Agent"; flow:established,to\_server; http.user\_agent; bsize:46; content:"Mozilla/4.0 (compatible|3b 20|MSIE 6.1|3b 20|Windows NT|29|"; fast\_pattern; reference:url,blog.didierstevens.com/2015/03/16/quickpost-metasploit-user-agent-strings; classtype:bad-unknown; sid:2021060; rev:4; metadata:created\_at 2015\_05\_06, confidence High, signature\_severity Informational, tag Description\_Generated\_By\_Proofpoint\_Nexus, updated\_at 2024\_03\_10;)



Ok so the rules cannot use certain characters, so they use things like |3b 20| to represent characters. My requests won't match the rules, I need to replace the hex notation with the actual characters. I found this when I realized that the content was larger than the bsize. i looked up what bsize is in Suricata rules, and the table is at the top of that page. Bsize is an unsigned 64-bit integer that is used to match the length of the buffer. Their example is: https:// must be written as http|3a|//. That should shrink the char count from 59 down 13 to the expected bsize of 46.

https://wordcounter.net/character-count

https://docs.suricata.io/en/latest/rules/payload-keywords.html

https://www.duplichecker.com/hex-to-text.php



|61| is a

|61 61| is aa

|41| is A

|21| is !

|0D| is carriage return

|0A| is line feed

"     |22|

;     |3B|

:     |3A|

|     |7C|





3b 20 = ;

29    = ) >> this makes sense, it would close out the rule early if it was in the string.



curl -H "http.user\_agent" -A "Mozilla/4.0 (compatible|3b 20|MSIE 6.1|3b 20|Windows NT|29|" -fk http://www.ebay.com

curl -H "http.user\_agent" -A "Mozilla/4.0 (compatible|3b 20|MSIE 6.1|3b 20|Windows NT|29|" -H "MSF" -fk http://www.ebay.com

curl -H "http.user\_agent" -A "Mozilla/4.0 (compatible|3b 20|MSIE 6.1|3b 20|Windows NT|29|" -H "Meterpreter" -fk http://www.ebay.com

curl -A "http.user\_agent" -H "Mozilla/4.0 (compatible|3b 20|MSIE 6.1|3b 20|Windows NT|29|" -H "Meterpreter" -fk http://www.ebay.com

curl -A "http.user\_agent" -H "Mozilla/4.0 (compatible|3b 20|MSIE 6.1|3b 20|Windows NT|29|" -fk http://www.ebay.com

curl -A "http.user\_agent" -H "Mozilla/4.0 (compatible; MSIE 6.1; Windows NT)" -fk http://www.ebay.com

curl -A "http.user\_agent" -H "Mozilla/4.0 (compatible;MSIE 6.1;Windows NT)" -fk http://www.ebay.com

curl -H "http.user\_agent" -A "Mozilla/4.0 (compatible;MSIE 6.1;Windows NT)" -fk http://www.ebay.com

curl -A "http.user\_agent" -H "Mozilla/4.0 (compatible; MSIE 6.1; Windows NT)" -fk http://www.ebay.com >> it was at this point that I realized I missed the alert, it was P2 but in there!



I find it really funny tbh first off, that something suspected to be MSF Meterpreter is only P2, and even funnier that a Steam user-agent gets a P1 as a "potential policy violation" lol.



================================


11/14/26



Ok so I am getting how Suricata rules work quite a bit better. I might pivot now to see if I can cause other types of alerts to pop up. I think this means read some other rules, and try to break them! But first, hold up, I have to do this one bc why is this a rule lmao. Ok so it took quite a bit of trial and error, and also reading about user-agent headers. Adding /1.0 to the BeeMovie header made it fire a P3 alert lol.

https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/User-Agent



alert http $HOME\_NET any -> $EXTERNAL\_NET any (msg:"ET USER\_AGENTS BeeMovie Related Activity"; flow:established,to\_server; http.user\_agent; content:"BeeMovie/"; startswith; classtype:misc-activity; sid:2030050; rev:4; metadata:affected\_product Android, attack\_target Client\_Endpoint, created\_at 2020\_04\_29, deployment Perimeter, confidence High, signature\_severity Minor, tag Description\_Generated\_By\_Proofpoint\_Nexus, updated\_at 2024\_03\_12;)



curl -A "http.user\_agent" -H "BeeMovie/" -fk "http://www.ebay.com"

curl -H "http.user\_agent" -A "BeeMovie/" -fk "http://www.ebay.com"

curl -H "http.user\_agent" -H "BeeMovie/" -fk "http://www.ebay.com"

curl -A "http.user\_agent" -H "BeeMovie/" -H "Android" -fk "http://www.ebay.com"

curl -H "http.user\_agent" -A "BeeMovie/" -H "Android" -fk "http://www.ebay.com"

curl -A "http.user\_agent" -A "BeeMovie/" -fk "http://www.ebay.com"

curl -A "http.user\_agent" -A "BeeMovie/" -H "Android" -fk "http://www.ebay.com"

curl -H "http.user\_agent" -A "Beemovie/Android" -fk "http://www.ebay.com"

curl -H "http.user\_agent" -A "BeeMovie/Android" -fk "http://www.ebay.com"

curl -H "http.user\_agent" -A "BeeMovie/1.0" -fk "http://www.ebay.com"



================================



That BeeMovie one finally helped me figure out the Feebs worm alert!!! I tried to apply the /1.0 and add the final ")" to close out the header. When that didn't work, I saw that "Mozilla/4.7 \[en] (WinNT" was in the content parameter, so I Googled that exactly, and found an old Oracle Fusion Idoc Script guide that had the rest of the user-agent filled out, with (WinNT; U). This pops a P1 alert on Suricata!

https://docs.oracle.com/html/E10726\_01/c06\_core\_ref076.htm



curl -A "Mozilla/4.7 \[en] (WinNT/1.0)" -H "http.user\_agent" -fk http://www.ebay.com

curl -A "Mozilla/4.7 \[en] (WinNT 1.0)" -H "http.user\_agent" -fk http://www.ebay.com

curl -A "Mozilla/4.7 \[en] (WinNT; U)" -H "http.user\_agent" -fk http://www.ebay.com







Commands that trigger alerts, count: 7

P1:

curl -X GET -H "user-agent: Valve/Steam HTTP Client" -f http://www.ebay.com

curl -H "http.user\_agent" -A "WORKED" -fk http://www.ebay.com

curl -H "http.user\_agent" -A "MacShield" -H "Mac" -fk http://www.ebay.com

curl -A "Mozilla/4.7 \[en] (WinNT; U)" -H "http.user\_agent" -fk http://www.ebay.com



P2:

curl -A "DxD" -H "http.user\_agent" -fk http://www.ebay.com 

curl -H "http.user\_agent" -A "Mozilla/4.0 (compatible; MSIE 6.1; Windows NT)" -fk http://www.ebay.com



P3:

curl -H "http.user\_agent" -A "BeeMovie/1.0" -fk "http://www.ebay.com"











All citations in one place:

https://www.tcpdump.org/manpages/tcpdump.1.html

https://github.com/lcpdn/docs-suricata/blob/master/emerging-user\_agents.rules

https://forum.suricata.io/t/performance-highly-dependent-on-flow-established/1495/3

https://stackoverflow.com/questions/63908328/setting-up-a-server-that-allows-any-client-to-connect

https://realpython.com/python-http-server/

https://openwrt.org/docs/guide-user/network/routing/routes\_configuration

https://www.ibm.com/docs/en/qsip/7.4.0?topic=hierarchy-acceptable-cidr-values

https://curl.se/docs/manpage.html

https://stackoverflow.com/questions/10079707/https-connection-using-curl-from-command-line

https://stackoverflow.com/questions/4212503/how-can-i-set-the-request-header-for-curl

https://forum.suricata.io/t/how-to-get-list-of-all-enabled-suricata-rules/2936/3

https://docs.suricata.io/en/latest/quickstart.html

https://stackoverflow.com/questions/16956810/find-all-files-containing-a-specific-text-string-on-linux

https://ss64.com/bash/grep.html

https://reqbin.com/req/c-ekublyqq/curl-user-agent

https://wordcounter.net/character-count

https://docs.suricata.io/en/latest/rules/payload-keywords.html

https://www.duplichecker.com/hex-to-text.php

https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/User-Agent

https://docs.oracle.com/html/E10726\_01/c06\_core\_ref076.htm























