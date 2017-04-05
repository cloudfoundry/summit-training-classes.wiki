* Services->Network & Content Delivery->VPC
* Start VPC Wizard
* VPC with a single public subnet
  * Use defaults if not specified below
    * VPC Name: bosh-cf
    * Availiability - us-east-1a has the most resources. This is a choice though.
    * Subnet name - bosh-public-net   <-- Giving a name here allows for a meaningful name in the list of subnets.
* Services->Compute->EC2
  * Security Groups
  * Create Security Group push button
  * Dialog displays
    * Security Group name: bosh-cf-sg
    * Description: Security Group for Bosh
    * VPC: bosh-cf
    * Click Create push button
* Select security from the list - bosh-cf-sg
* In the bottom tabs select "Inbound Rules"
  * Click Edit
  * Add Rule push button
  * Type: All TCP
  * Source: "Custom" from drop down
  * Source: <Select bosh-cf-sg from autocomplete>
  * Add Rule push button
  * Type: All UDP
  * Source: <Select bosh-cf-sg from autocomplete>
  * Add Rule push button
  * Type: SSH (22)
  * Source: Select "My IP" from drop down.
  * Add Rule push button
  * Type: Custom TCP Rule
  * Port Range: 6868
  * Source: Select "My IP" from drop down.
  * Add Rule push button
  * Type: Custom TCP Rule
  * Port Range: 25555
  * Click "Save"
* Staying on the EC2 Dashboard under Network & Security select "Key Pairs"
  * Create Key Pair push button
    * Key pair name: bosh
      * Private key is displayed on Mac or downloaded to Downloads area.
      * Move this file to your ~/.ssh directory
      * cd ~/.ssh
      * chmod 400 <your private key file>