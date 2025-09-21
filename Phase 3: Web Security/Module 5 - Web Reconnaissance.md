****
To install go 
	``$:sudo apt install golang
# <span style="color:rgb(0, 176, 240)">Passiv Subdomain Enumeration</span>
#### Ip and ASN finding
##### Tool for ASN & IP Discovery 
<span style="color:rgb(255, 255, 0)">whois</span> or online <span style="color:rgb(255, 255, 0)">ASN lookup</span> tools (<span style="color:rgb(255, 255, 0)">bgp.he.net</span>)
##### <span style="color:rgb(0, 176, 80)">Asnmap</span>
	Instalation
		$: go install github.com/projectdiscovery/asnmap/cmd/asnmap@latest
Need API key go to : https://cloud.projectdiscovery.io create account 
my API key = 8a119fb6-c18b-47c0-a611-890b4de93fed
To authenticate <span style="color:rgb(0, 176, 80)">Asnmap</span>
		``$:asnmap -auth
	command to use <span style="color:rgb(0, 176, 80)">Asnmap</span>
		``$:asnmap -d googel.com  //** finding an IP
		``$:asmap -org "Tesla"
		
<span style="color:rgb(0, 176, 80)">Reverse IP Lookup </span>

This technique helps you find other domains hosted on same ip address it useful when a shared hosting server is used for multiple sites
<span style="color:rgb(0, 176, 80)">TO user reverse IP Lookup</span>
shu	https://rapiddns.io
	https://viewdns.info
Using <span style="color:rgb(0, 176, 80)">Shodan</span> for port & Service Recon <span style="color:rgb(0, 176, 80)">Censys, Fofa, Zoomeye</span>
![[photo_2025-09-04_17-20-10.jpg]]
#### Subdomain Enumeration
Subdomain reconnaissance is the process of discovering all the subdomains that belong to a target domain.subdomains are often forgotten  or misconfigured
#### <span style="color:rgb(255, 192, 0)">Passive Subdomain Enumeration</span>
#### Tool

##### <span style="color:rgb(0, 176, 80)">Subfinder</span>
	Installation
$: go install -v http://github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
	Command 
	``$: subfinder -d google.com | tee -a subdomins
	``$ cat domin | subfinder
<span style="color:rgb(255, 0, 0)">Best Performance is by discovering 2nd,3rd subdomains</span>
##### <span style="color:rgb(0, 176, 80)">Assetfinder</span>
	Installation
  $: go install -v http://github.com/tomnomnom/assetfinder@latest
    Command to use
    ``$:assetfinder --subs-only googel.com
    ``$: cat domin | assetfinder --subs-only
##### <span style="color:rgb(0, 176, 80)">Findomain</span>
	Installation
$: wget https://github.com/Findomain/Findomain/releases/download/9.0.4/findomain-linux.zip
	``$: unzip findomain-linux.zip
	``$: chmod +x findomain
	``$: sudo mv findomain  /usr/bin
Command to use
	``$: findomain -f domain --quiet --no-wildcards | tee -a subdomain
	
##### <span style="color:rgb(0, 176, 80)">Amass</span>
	Installation
$:wget https://github.com/owasp-amass/amass/releases/download/v4.2.0/amass_Linux_amd64.zip
	``$: unzip amass_Linux_amd64.zip
	``$: sudo mv amass_Linux_amd64/amass  /usr/bin
Command to use
	``$: amass enum -passive -d google.com -o amass.result
# <span style="color:rgb(0, 176, 240)">Active Subdomain Enumeration</span>
	send real time queries DNS requests to discover subdomainssudo
## TOOL 
##### <span style="color:rgb(0, 176, 80)">DNSValidator</span>
 we need to have  IP list Resolvers from git:-git :https://github.com/trickest/resolvers
 Installation  this list is a domin ip servers
		``$: git clone https://github.com/trickest/resolvers
		find the resolver.txt 
		
		Command to resolver
		
			$:dnsvalidator -tL resolvers/resolver.txt -o myresolver.txt`` 
##### <span style="color:rgb(0, 176, 80)">Massdns </span>
To find Word list go to Assetnotes  https://wordlists-cdn.assetnote.io/data/manual/best-dns-wordlist.txt
	Installation
		``   $: git clone cdhttps://github.com/danielmiessler/SecLists
	   	   ``$: git clone https://github.com/blechschmidt/massdns.git
	   	   ``$: cd massdns
	   	   ``$: sudo make install 
		
##### <span style="color:rgb(0, 176, 80)">Shuffledns</span>
Installation
	go install -v github.com/projectdiscovery/shuffledns/cmd/shuffledns@latest

	Command to shuffleddns
		
	$: shuffledns -d googel.com -w /opt/seclists/Discovery/DNS/best-dns-wordlist.txt -r resolvre.txt -mode bruteforce | tee or (-o "name for file")	
##### <span style="color:rgb(0, 176, 80)">Subdomain Brute-forcing with FFUF</span>

		Command to FFUF
		
		$: ffuf -w /opt/seclists/Discovery/DNS/best-dns-wordlist.txt -u https://FUZZ.google.com -c

##### <span style="color:rgb(0, 176, 80)">CSP Headers</span>

Content Security Policy response headers often reference valid subdomains to load scripts or resources.
		Installation 
			``$: go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
				``$: curl  -s -I -L "https://www.google.com"
		Command to <span style="color:rgb(0, 176, 80)">httpx</span>
		
				``$:cat subdomains | httpc -csp-probe | tee -a new_subdomins
				
				
#### <span style="color:rgb(0, 176, 80)"><span style="color:rgb(0, 176, 80)">TLS Probig</span></span>

<span style="color:rgb(0, 176, 80)"></span>It uses from the SSL / TLS handshake (secure socket layer / transport layer security)
	installation
			``$:- go install github.com/glebarez/cero@latest
			
		Command to use core
		
			$: cat subdomins | cero | tee -a cero.subdomins
#### <span style="color:rgb(0, 176, 80)">Zone Transfer </span>

Is a mechanism used between Dns servers to synchronize dns record.
AXFR (Authoritative Transfer) is the common dns query type used zone transfers
	- Hostnames
	- subdomes
	- internal servers
	- ip ranges
	
	1.Identify Name servers from the domain
			$:dig NS example.com
	 2.Tray AXFR query against each name server:
			 $:dig axfr example.com @ns1.example.com
			 $:dig axfr example.com @ns2.example.com
	 3. Performing Zone transfer with  host		 
			$:host -t axfr exampel.com ns2.example.com

To combine all information in one domain file, befor that to clean the denominator (https)
		``$:cat csp.sub | cut -d "/" -f3 
		``$:cat csp.sub | cut -d "/" -f3 | anew subdomins.txt
		``$: cat shuffle.sub | anew subdomins.txt
		``$: wc -l subdomins.txt
	on vim subdomins.txt clean duplicating 
		``:%!grep 'name to be remove'
		``:%!sort -u
		
#### <span style="color:rgb(0, 176, 80)">Httpx</span> (Identifying http services)
Httpx is a powerful tool that takes of domains/ip and tells you which are serving Http/s content it use to find live domains and IP
	- Follow redirects
	- Shows status codes(200,403.500)
	- Displays title, technologies and more
		Installation
			``$:- go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
		Command using httpx use --help to find option 
			
		$:cat subdomins.txt | httpx -title -sc -ip | tee alive 
		
		$: cat: subdomins,txt | httpx -sc -title -ip -cname -cdn -vhost -fr -fhr -ports http:80,https:443,http:8080,https:8443,https:8080,http:8443 -tech-detect |tee alive_httpx
		

<span style="color:rgb(255, 0, 0)"><b>TO filter out the IP</b> </span>
    ``$: cat alive | cut -d "]" -f5 | cut -d "[" -f2 | grep -E '^[0-9]'
	``$: cat alive | cut -d "]" -f5 | cut -d "[" -f2 | grep -E '^[0-9]' | sort -u |anew ip.txt
				
### <span style="color:rgb(0, 176, 80)">Port & Service Scanning</span>
Reveals exposed services (HTTP,FTP,SSH)
Helps identify misconfigured or forgotten applications
Shows what's publicly accessible 

<span style="color:rgb(0, 176, 80)">Masscan </span>is one the fastest scanners 
	to collect port number from seclists use this 
	
	``/opt/seclists/Discovery /Infrastucture/common-http-ports.txt
	
		``$: cat /opt/seclists/Discovery/Infrastructure/Common-http-ports.txt | tr '\n' ','
		copy the port number 
		To find IP ``bgp.ne.net
		
Command using <span style="color:rgb(0, 176, 80)">masscan</span>
	
	$: sudo masscan -p80,433 213.55.96.0/24 --rate=1000 or
	$: sudo masscan -iL ips.txt -p1-65535 --rate 1000 -oG masscan_resualt.txt
	
#### <span style="color:rgb(255, 255, 0)">Scanning for service version</span>
		$:nmap -sV -p22,80,443 192.168.96.151
##### <span style="color:rgb(255, 255, 0)">VHOST </span>
allow multiple domisn names to be hosted on the same server and ip address
the web server responds differently based on the host header in the HTTP request

##### <span style="color:rgb(255, 255, 0)">VOHST Enumeration</span>

Command to use <span style="color:rgb(0, 176, 80)">ffuf</span>
		``$:ffuf -u https//google.com -H "HOST: FUZZ.google.com" -w  /opt/seclists/Discov ery/DNS/subdomins-top1million-5000.txt -c
to **calibration** on <span style="color:rgb(0, 176, 80)">ffuf</span>
		``$:ffuf -u https//google.com -H "HOST: FUZZ.google.com" -w  /opt/seclists/Discovery/DNS/subdomins-top1million-5000.txt -c -ac
			
##### Organizing Assets or pen test
to make a task list on obsidian Command: ``$:cat aliv | cut -d '' -f1
					to add chick list: ``$:cat aliv.subdomin |sed 's/http/-[] http/'
# <span style="color:rgb(255, 0, 0)">Content Discovery </span>
#### <span style="color:rgb(0, 176, 80)">FUZZING</span> : <span style="color:rgb(0, 176, 80)">Directoty and Route Discovery</span>
Domain or subdomain hidden files, directories or routes![[photo_2025-09-03_16-27-21.jpg]]
command to use directory ffuz
		``$:ffuf -c -w /opt/seclists/Discovery/Web-Content/raft-medium-directories.txt -u "https://googl/FUZZ"
		![[photo_2025-09-03_18-02-44.jpg]]
		``$:ffuf -c -w /opt/seclists/Discovery/Web-Content/raft-medium-directories.txt -u "https://googl/FUZZ" -fc 500
	<span style="color:rgb(255, 255, 0)">File Discovery by Extension like .php ,.bak, .zip</span>
		``$:ffuf -c -w /opt/seclists/Discovery/Web-Content/raft-medium-directories.txt -u "https://googl/FUZZ" -**e** .php,.bak,.zip -mc all
<span style="color:rgb(255, 255, 0)">Smart Fuzzing </span>
		Build Smarter wordlists
		GOal: Discover unique attack Surfaces 
			``$:ffuf -c -w /opt/seclists/Discovery/Web-Content/raft-medium-directories.txt -u "https://FUZZapi.googl.com"
		Recursive Fuzzing
			``$:ffuf -c -w /opt/seclists/Discovery/Web-Content/raft-medium-directories.txt -u "https://FUZZapi.googl.com" -recursion -recursion-depth 3
		<span style="color:rgb(255, 255, 0)">Fuzzing Uncommon HTTP Methods</span>
		should aim for less common HTTP met hods like <span style="font-weight:bold; color:rgb(255, 255, 0)">PUT</span>,<span style="color:rgb(255, 255, 0)">DELETE,and TRACE</span> 
			``$:ffuf -c -w /opt/seclists/Discovery/Web-Content/common.txt -u "https://api.googl.com/FUZZ" -X PUT
		<span style="color:rgb(255, 255, 0)">Authenticated Fuzzing</span>
			``$:ffuf -c -w /opt/seclists/Discovery/Web-Content/common.txt -u "https://api.googl.com/FUZZ" -H "cookie: session=abc123"
<span style="color:rgb(255, 0, 0)">Fuzzing Safety</span>
		<span style="color:rgb(255, 255, 0)">key FFUF Options</span>
			-t (threads): Number of concurrent requests(-t 1)
			-rate (rate limit): Requests per second(-rate 10)
			-p (Delay): Respect delays with -p 0.2(0.2 pause per request)
				``$:ffuf -c -w /opt/seclists/Discovery/Web-Content/common.txt -u "https://api.googl.com/FUZZ" -t 1 reat 10 -p 0.2
#### <span style="color:rgb(255, 255, 0)">Crawling and content discovery </span>
looking for User-agent
is the process of automatically vising all links on website to discover internal pages ,parameters or resources like hidden <span style="color:rgb(138, 68, 193)">routes</span> (/<span style="color:rgb(255, 0, 0)">admin</span>, /<span style="color:rgb(255, 0, 0)">devbug</span>), <span style="color:rgb(138, 68, 193)">parameters</span> (?id=,?search=) and links <span style="color:rgb(138, 68, 193)">javascript </span>files <span style="color:rgb(138, 68, 193)">api</span> 

<span style="color:rgb(0, 176, 80)">Katana</span>
	Installation
		$:go install github.com/projectdiscovery/katana/cmd/katana@latest
	command to use crawling is <span style="color:rgb(0, 176, 80)">Katana</span> 
			``$: katana -u https://googel.com or
			``$: cat alive.domain | katana | tee katana.result
<span style="color:rgb(0, 176, 80)">URLfinder</span>
	Installation 
		$:go install -v github.com/projectdiscovery/urlfinder/cmd/urlfinder@latest	
	Command to use
			``$:urlfinder -d google.com
			``$:cat alive.domain | urlfinder | tee urlfinder.txt
<span style="color:rgb(0, 176, 80)">Discovering Hidden Content</span>
Beyond crawling live pages, you can historic or config files to uncover sensitive paths that are no longer linked directly, like <span style="color:rgb(255, 0, 0)">deleted routes</span>, <span style="color:rgb(255, 0, 0)">forgotten admin<br></span>Tools:- <span style="color:rgb(0, 176, 80)">Wayback Machine, Getallurls And robots.txt & sitemap.xml</span>
To Access [httos://example.com/robots.txt]
		  https://example.con/sitemap.xml
<span style="color:rgb(0, 176, 80)">Wayback Machine</span> :http://web.archive.org/ 
	Installation
		- go install github.com/tomnomnom/waybackurls@latest
	Command to use
			``$: waybackurls google.com
Using waybackurls we can get different version of files
	Command to use
			``$: wsybackurls --get-versions https://course.google.com
		then to copy the file
			``$: wget 'the link for the url to copy'
<span style="color:rgb(0, 176, 80)">GAU -GetAllURLS</span>
	Installation
		- go install github.com/lc/gau/v2/cmd/gau@latest
	Command to use
			``$: gau google.com
<span style="color:rgb(255, 255, 0)">Final Mapping </span>
		![[photo_2025-09-07_20-11-31.jpg]]
<span style="color:rgb(255, 255, 0)">Technology Fingerprinting</span>
	![[photo_2025-09-07_21-52-33.jpg]]
	Command to use
			``$:whatweb http://googel.com



# <span style="color:rgb(255, 0, 0)">JavaScript Analysis</span>

Modern applications often use java script to load content, handle APIs, or control routing.By reviewing .js files, you can extract
	- Url endpoints 
	- secret paths
	- Hardcoded credentials or tokens and to Analyze view java script files in the briwser via 
	- [ ] View Devtools
	- [ ] Download and Search with tools secretfinder, linkfinder ,grep,gf
	- [ ] look for patterns <span style="color:rgb(146, 208, 80)">/api/ </span>, <span style="color:rgb(146, 208, 80)">fetch</span> , (<span style="color:rgb(146, 208, 80)">axios.get </span>, (<span style="color:rgb(146, 208, 80)">window.location, http, ://</span> 
Tools 
	to beautify
		``$: js-beautify -r filename
		``$: grep 'http' filename
![[photo_2025-09-09_20-38-10.jpg]]	
Identifying source Map by the file name like this committer 
<span style="color:rgb(0, 176, 80)">//#sourceMappingURL=main.google.com.chunk.js.map</span> Then Download the file and,
be for unpack  the file download using wgat 
		``$: wgate the file by adding .map
<span style="color:rgb(255, 255, 0)">Unpacking source-map</span>

	$:npm install source-map-unpacker -g
	$: node ../nod_modules/source-map-unpacker/unmap.js -p main.googel.com.chunk.js.map -o main(main folder)
Python Alternative
Installation 
		- git clone [https://github.com/rarecoil/unwebpack-sourcemap.git]
	Command
			``$: python3 ~/Exploit/unwebpack-sourcemap/unwebpack_sourcemap.py --local main.google.js.map main --mke-directory
<span style="color:rgb(255, 255, 0)">De-obfuscation</span>
 Some java script is obfuscated intentionally made unreadable
 Website [http://deobfuscate.io] 
<span style="color:rgb(255, 255, 0)">Building custom word lists</span>

 