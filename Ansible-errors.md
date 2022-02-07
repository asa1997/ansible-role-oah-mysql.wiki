## Errors from collections

- Make sure ansible version is not less than 2.5.9 in the VM.
- To install latest version of ansible, follow the steps below.
  
   - Configure PPA on the system
 
           $ sudo apt update
           $ sudo apt upgrade
           $ sudo apt install software-properties-common

   - add ppa:ansible/ansible to your system’s Software Source
          
           $ sudo apt-add-repository ppa:ansible/ansible

   - update your repos:

           $ sudo apt update

   - Install ansible

           $ sudo apt install ansible

- If you are still facing some errors, make sure the collection is present 

           $ ansible-galaxy collection list

- If it is not present use the below command to install it

           $ ansible-galaxy collection install <collection_name>

 

     