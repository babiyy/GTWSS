
# information
- Project Name: [realestate]
- Platform:[platform]
- Date:[]
## The team
- messages
# Scope
- Inscopes..
	-https://www.realestate.com.au   
- OutScopes
# Credentials


# Perform Recon
Passive 
##### <span style="color:rgb(0, 176, 80)">Subfinder</span>
	Command 
	$: subfinder -d realestate| tee -a subdomins
	$ cat domin | subfinder
<span style="color:rgb(255, 0, 0)">Best Performance is by discovering 2nd,3rd subdomains</span>
##### <span style="color:rgb(0, 176, 80)">Assetfinder</span>
	$:assetfinder --subs-only realestate
    $: cat domin | assetfinder --subs-only
##### <span style="color:rgb(0, 176, 80)">Findomain</span>
	
	
Command to use
	``$: findomain -f domain --quiet --no-wildcards | tee -a subdomain
##### <span style="color:rgb(0, 176, 80)">Amass</span>
	
Command to use
	``$: amass enum -passive -d google.com -o amass.result

# <span style="color:rgb(0, 176, 240)">Active Subdomain Enumeration</span>
	send real time queries DNS requests to discover subdomainssudo
##### <span style="color:rgb(0, 176, 80)">DNSValidator</span>
 we need to have  IP list Resolvers from git:-git :https://github.com/trickest/resolvers
 Installation  this list is a domin ip servers
		``$: git clone https://github.com/trickest/resolvers
		find the resolver.txt 
		
		Command to resolver
		
			$:dnsvalidator -tL resolvers/resolver.txt -o myresolver.txt`` 
##### <span style="color:rgb(0, 176, 80)">Shuffledns</span>
I
	Command to shuffleddns
		
	$: shuffledns -d realestate -w /opt/seclists/Discovery/DNS/best-dns-wordlist.txt -r resolvre.txt -mode bruteforce | tee or (-o "name for file")	
##### <span style="color:rgb(0, 176, 80)">Subdomain Brute-forcing with FFUF</span>
	Command to FFUF
		$: ffuf -w /opt/seclists/Discovery/DNS/best-dns-wordlist.txt -u https://FUZZ.realestate.com -c
##### <span style="color:rgb(0, 176, 80)">CSP Headers</span>
Content Security Policy response headers often reference valid subdomains to load scripts or resources.
Command to <span style="color:rgb(0, 176, 80)">httpx</span>
``$:cat subdomains | httpc -csp-probe | tee -a new_subdomins				
#### <span style="color:rgb(0, 176, 80)"><span style="color:rgb(0, 176, 80)">TLS Probig</span></span>
<span style="color:rgb(0, 176, 80)"></span>It uses from the SSL / TLS handshake (secure socket layer / transport layer security)
	Command to use core
		$: cat subdomins | cero | tee -a cero.subdomins
#### <span style="color:rgb(0, 176, 80)">Httpx</span> (Identifying http services)
		$:cat subdomins.txt | httpx -title -sc -ip | tee alive 
		$: cat: subdomins,txt | httpx -sc -title -ip -cname -cdn -vhost -fr -fhr -ports http:80,https:443,http:8080,https:8443,https:8080,http:8443 -tech-detect |tee alive_httpx
				
### <span style="color:rgb(0, 176, 80)">Port & Service Scanning</span>

<span style="color:rgb(0, 176, 80)">Masscan </span>is one the fastest scanners 
	to collect port number from seclists use this
	``/opt/seclists/Discovery /Infrastucture/common-http-ports.txt
		copy the port number 
		To find IP ``bgp.ne.net
Command using <span style="color:rgb(0, 176, 80)">masscan</span>

	$: sudo masscan -p80,433 108.139.60.91/24 --rate=1000 or
	$: sudo masscan -iL ips.txt -p1-65535 --rate 1000 -oG masscan_resualt.txt
#### <span style="color:rgb(255, 255, 0)">Scanning for service version</span>
		$:nmap -sV -p22,80,443 192.168.96.151
##### <span style="color:rgb(255, 255, 0)">VHOST </span>
allow multiple domisn names to be hosted on the same server and ip address
the web server responds differently based on the host header in the HTTP request
##### <span style="color:rgb(255, 255, 0)">VOHST Enumeration</span>

Command to use <span style="color:rgb(0, 176, 80)">ffuf</span>
		``$:ffuf -u https//google.com -H "HOST: FUZZ.realestate.com" -w  /opt/seclists/Discov ery/DNS/subdomins-top1million-5000.txt -c
to **calibration** on <span style="color:rgb(0, 176, 80)">ffuf</span>
		``$:ffuf -u https//google.com -H "HOST: FUZZ.realestate.com" -w  /opt/seclists/Discovery/DNS/subdomins-top1million-5000.txt -c -ac

# [Alive Subdomain]                                                   
[] http://about.realestate.com.au                                      
[] http://about.realestate.com.au   
[] http://adslot.realestate.com.au 
[] http://agentadmin.realestate.com.au 
[] http://agentadmin.realestate.com.au 
[] http://agent-elevate.realestate.com.au 
[] http://agent-elevate.realestate.com.au 
[] http://audience-selector.realestate.com.au 
[] http://audience-selector.realestate.com.au 
[] http://audience-selector.realestate.com.au 
[] http://audmax-ui.resi-product-prod-addons.realestate.com.au
[] http://badges.sec-team.realestate.com                    
[] http://badges.sec-team.realestate.com.au                      
[] http://cloud.email.realestate.com.au 
[] http://customer.realestate.com.au   
[] http://developer-portal-prod-us-east-1.partner-platform.realestate.com.au                     
[] http://developer-portal-prod-us-east-1.partner-platform.realestate.com.au                     
[] http://developer-portal-staging-us-east-1.partner-platform.realestate.com.au                  
[] http://developer-portal-staging-us-east-1.partner-platform.realestate.com.au 
[] http://direct-debit.corp.realestate.com.au 
[] http://direct-debit-key-rotation.corp.realestate.com.au 
[] http://direct-debit-key-rotation.corp.realestate.com.au     
[] http://direct-debit-key-rotation.corp.realestate.com.au     
[] http://directdebit.realestate.com.au  
[] http://directdebit.realestate.com.au        
[] http://git.realestate.com.au                
[] http://grants.realestate.com.au             
[] http://help.realestate.com.au               
[] http://help.realestate.com.au:8080          
[] http://homeloans.realestate.com.au          
[] http://homeloans.realestate.com.au          
[] http://media.realestate.com.au              
[] http://partner.e2e.realestate.com.au        
[] http://partner.realestate.com.au            
[] http://partner.realestate.com.au            
[] http://premiumads-cdn.realestate.com.au 
[] http://premiumads-cdn.realestate.com.au 
[] http://premiumads-cdn.realestate.com.au                      
[] http://premiumads-cdn.realestate.com.au                       
[] http://promote.realestate.com.au            
[] http://promote.realestate.com.au            
[] http://reaxml.realestate.com.au             
[] http://reaxml.realestate.com.au             
[] http://reaxml.realestate.com.au             
[] https://about.realestate.com.au             
[] https://about.realestate.com.au             
[] https://adslot.realestate.com.au            
[] https://agentadmin.realestate.com.au        
[] https://agentadmin.realestate.com.au        
[] https://agent-elevate.realestate.com.au                             
[] https://agent-elevate.realestate.com.au                            
[] https://audience-selector.realestate.com.au                       
[] https://audience-selector.realestate.com.au                         
[] https://audience-selector.realestate.com.au                        
[] https://audmax-ui.resi-product-prod-addons.realestate.com.au       
[] https://audmax-ui.resi-product-staging-addons.realestate.com.au
[] https://audmax-ui.resi-product-staging-addons.realestate.com.au    
[] https://badges.sec-team.realestate.com.au                       
[] https://badges.sec-team.realestate.com.au                      
[] https://cloud.email.realestate.com.au       
[] https://customer.realestate.com.au          
[] https://developer-portal-prod-us-east-1.partner-platform.realestate.com.au                    
[] https://developer-portal-prod-us-east-1.partner-platform.realestate.com.au                    
[] https://developer-portal-staging-us-east-1.partner-platform.realestate.com.au  
[] https://developer-portal-staging-us-east-1.partner-platform.realestate.com.au                 
[] https://direct-debit.corp.realestate.com.au                        
[] https://direct-debit-key-rotation.corp.realestate.com.au     
[] https://direct-debit-key-rotation.corp.realestate.com.a   
[] https://direct-debit-key-rotation.corp.realestate.com.au    
[] https://directdebit.realestate.com.au       
[] https://directdebit.realestate.com.au       
[] http://secure.realestate.com.au             
[] https://git.realestate.com.au               
[] https://grants.realestate.com.au            
[] https://help.realestate.com.au              
[] https://homeloans.realestate.com.au         
[] https://homeloans.realestate.com.au         
[] https://media.realestate.com.au             
[] http://smetrics.realestate.com.au           
[] https://ohhai.sec-team-staging.realestate.com.au                   
[] https://ohhai.sec-team-staging.realestate.com.au                  
[] https://partner.e2e.realestate.com.au       
[] https://partner.realestate.com.au           
[] https://partner.realestate.com.au           
[] https://premiumads-cdn.realestate.com.au                     
[] https://premiumads-cdn.realestate.com.au                   
[] https://promote.realestate.com.au           
[] https://promote.realestate.com.au           
[] https://realtair-sell.realestate.com.au                         
[] https://reaxml.realestate.com.au 
[] https://reaxml.realestate.com.au            
[] https://reaxml.realestate.com.au            
[] https://secure.listings-prod.realestate.com.au                 
[] https://secure.listings-test.realestate.com.au                
[] https://secure.realestate.com.au            
[] https://smetrics.realestate.com.au          
[] https://video.realestate.com.au             
[] https://view.email.realestate.com.au        
[] https://www.careers.realestate.com.au       
[] http://video.realestate.com.au              
[] http://view.email.realestate.com.au         
[] http://www.careers.realestate.com.au  


