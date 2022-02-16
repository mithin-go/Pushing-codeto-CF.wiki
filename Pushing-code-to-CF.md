***
1.Pre–requisite – (CF CLI)
***

The cf CLI is the official command line client for Cloud Foundry.

 1.1Mac OS X Installation

    Using homebrew : brew install cloudfoundry/tap/cf-cli@8

    Using Compressed binaries/Installer : Download the package and install  

       https://github.com/cloudfoundry/cli/wiki/V8-CLI-Installation-Guide#installers-and-compressed-binaries

 1.2 Windows

   Install the CF file(check with Sandeep for the file)  in your system and login to CF CLI.
 
   Once you install open the command prompt and go to the following path
   C:\Users\<UserID>\AppData\Roaming\Cloud Foundry

 1.3 Verify the installation and connect to HSDP CF 

   Run the following command

  cf8 login -a https://api.cloud.pcftest.com -u <username>
  enter the password 

   Verify the provisioning  
 
   Authenticating...
   OK



***
2. Create Sample Application in local machine. 
***

refer git@github.com:ps-sarath/sre-demo-springboot for a sample app

Manifest.yml file - Manifests provide consistency and reproducibility, and can help you automate deploying apps.

Services – Provide “elastic APM” service name. 

Use “CF8 service” to fetch available service names in CF for your Org and Space.  

***
3. Push Application to CF
***

From the directory that contains the apps and the manifest, run:

“cf8 push” 

Use “cf8 apps” command to view the installed on APPs on CF 


