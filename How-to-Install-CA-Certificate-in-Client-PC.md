# How to Install CA Certificate in Client PC.  
Following command in administrative mode can be used to install certificate in trusted root of the client pc.   Rename CANAME with correct name.  This command should be running from the path in which this certificate is available.  

`certutil -addstore "Root" "CANAME.crt"`

**Manual installation process .**

Certificate can also be installed manually . Double click and open the certificate and use the “Install certificate” option. 

![image](https://user-images.githubusercontent.com/65699173/195336678-9939b263-c03f-4a75-941c-628f683a7180.png)

Which will open the Certificate Installation Wizard 

![image](https://user-images.githubusercontent.com/65699173/195336728-4dd7b405-50da-4c4d-8635-118325c694fb.png)

If the certificate has to be installed for all users , then select Local machine .  Windows warning message will show related installation of certificate , one accept the same , following dialing will prompt to select the certificate location.  

![image](https://user-images.githubusercontent.com/65699173/195336784-107deaae-e1f6-451f-aeae-38641fd2313a.png)

Select Place all certificates in the following store and browse. From the list of folders choose “Trusted Root Certificate Authorities” .

![image](https://user-images.githubusercontent.com/65699173/195336822-679faf1c-ade0-47a0-add4-7d4b6123ae93.png)

Once we complete this selection , select Next which will show the setting summary. 

![image](https://user-images.githubusercontent.com/65699173/195336882-e18825d8-8090-47e8-81a5-e0034ca57c39.png)

Select Finish button which will install certificate in the store.  
Now to see the certificate is installed correctly ,  type “certlm” from command prompt or “manage computer certificate” from windows search.    This will open the Local compute certificate store.  Select Trusted Root Certification . Once the Certificates is selected this will list the entire trusted certificate in the system. Cross check and see your CA certificate is installed.  

