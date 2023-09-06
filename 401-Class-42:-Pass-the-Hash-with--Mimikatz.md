[What is Mimikatz?](https://www.varonis.com/blog/what-is-mimikatz/)

## Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work..
1. Pass the hash - Attackers use Mimikatz to pass the exact hash string to log in to the target computer.
1. Pass the ticket -  Mimikatz Provides functionality for a user to pass the kerberos ticket to another computer and log in with that user's ticket. 
1. Overpass the hash - Technique passes a unique key obtained from a domain controller to impersonate a user
1. Kerberoast golden tickets - a golden ticket gives you non-expiring domain admin credentials to any computer on the network. 
1. Kerberoast silver tickets - Grants a user a TGS ticket that's used to log into any services on the network. 
1. Pass the cache - Generally the same as pass-the-ticket, but uses the saved and encrypted login data on a Mac/Unix/Linux system. 

## What are four ways we can defend against Mimikatz attacks? Explain how two of the mitigations can stop Mimikatz.
1. Change admin privileges -  Limiting admin privileges to only users who need them. 
1. Change caching policy - Windows caches password hashes that were recently used through their system registry. Mimikatz can then gain access to these cached passwords, which is why its important to change your default settings to cash zero recent passwords.  Can be accessed through Windows Settings > Local Policy> Security Options> Interactive Logon 
1. Turn off debugging privileges 
1. Increase local security authority 