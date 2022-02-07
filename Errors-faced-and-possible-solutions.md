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

## failed: [127.0.0.1] (item=[u'MySQL-python']) => {"ansible_loop_var": "item", "changed": false, "cmd": ["/usr/bin/pip2", "install", "-U", "--force-reinstall", "MySQL-python"], "item": ["MySQL-python"], "msg": "stdout: Collecting MySQL-python\n  Downloading https://files.pythonhosted.org/packages/a5/e9/51b544da85a36a68debe7a7091f068d802fc515a3a202652828c73453cad/MySQL-python-1.2.5.zip (108kB)\n    Complete output from command python setup.py egg_info:\n    sh: 1: mysql_config: not found\n    Traceback (most recent call last):\n      File \"<string>\", line 1, in <module>\n      File \"/tmp/pip-build-A1lzG0/MySQL-python/setup.py\", line 17, in <module>\n        metadata, options = get_config()\n      File \"setup_posix.py\", line 43, in get_config\n        libs = mysql_config(\"libs_r\")\n      File \"setup_posix.py\", line 25, in mysql_config\n        raise EnvironmentError(\"%s not found\" % (mysql_config.path,))\n    EnvironmentError: mysql_config not found\n    \n    ----------------------------------------\n\n:stderr: Command \"python setup.py egg_info\" failed with error code 1 in /tmp/pip-build-A1lzG0/MySQL-python/\n"}

Solution >> Make sure all the below packages are installed.

  - mysql-client
  - libmysqlclient-dev
  - build-essential
  - python-dev
  - libmysqlclient-dev

