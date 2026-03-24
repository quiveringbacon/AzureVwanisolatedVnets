# Azure Vwan Isolated Vnets

Just a quick example of isolating vnets with route tables in a vhub. This creates a vwan and a 4 spoke vnets with VM's connected to the vhub. It creates 2 custom route tables, Red and Blue, that isolate the vnets as shown below. You'll be prompted for the resource group name, location where you want the resources created, your public ip and username and password to use for the VM's. NSG's are placed on the default subnets of each vnet allowing RDP access from your public ip. This also creates a logic app that will delete the resource group in 24hrs.

<img width="809" height="716" alt="isolated" src="https://github.com/user-attachments/assets/45e9ef0c-602e-4b74-aed3-5c58aa79d4b6" />

You can run Terraform right from the Azure cloud shell by cloning this git repository with "git clone https://github.com/quiveringbacon/AzureVwanisolatedVnets.git ./terraform".
