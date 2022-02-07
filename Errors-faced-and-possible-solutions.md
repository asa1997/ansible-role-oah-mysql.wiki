## fatal: [127.0.0.1]: FAILED! => {"changed": false, "msg": "The PyMySQL (Python 2.7 and Python 3.X) or MySQL-python (Python 2.X) module is required."}

Solution:- Install MySQL-python with python2.x and python-pip. 

1. Install the following packages first using apt
  - mysql-server
  - mysql-client
  - libmysqlclient-dev
  - build-essential
  - python-dev
  - libmysqlclient-dev

2. Install python-pip

       - name: Install python-pip
         become: true
         shell: | 
           apt install python-pip -y

3. Install MySQL-python through pip

       - name: Install the MySQL-python through pip
         become: true
         pip:
           name: "{{ item }}"
           state: forcereinstall
         with_items:
           - MySQL-python
