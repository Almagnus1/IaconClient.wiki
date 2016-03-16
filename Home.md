Welcome to the IaconClient wiki!  
  
We're now in Beta!  
  
When setting up the client, be sure to setup the Almagnus1/IaconConfig repo at overrides\config .  
  
Failure to do this will result in the client not having the configs. Have a separate repo for the configs allows for sychronization between the client and server, keeping both in sync.  
  
Client build steps:  
1. On Windows in PowerShell with admin privileges, navigate to IaconClinet\build
2. .\Clean-Repo.ps1  
3. .\Gen-Client.ps1  
4. .\Cleanup.ps1  

The **Clean-Repo** script creates a copy of the repo in the build folder that has the correct file structure, but doesn't have the build folder or any git files or folders.  **Gen-Client** will create the zip archive from the folder created by **Clean-Repo**, and **Cleanup** will delete the folder created by **Clean-Repo**.