Welcome to the practice-scripts wiki!

Setup python 36 with Centos7

- _be root or use sudo _

### Software Collections, also known as SCL is a community project that allows you to build, install, and use multiple versions of software on the same system, without affecting system default packages.

`yum install centos-release-scl` 

`yum install rh-python36`

### This is will set the newly installed py36 as default on your machine
`scl enable rh-python36 bash`

### Install all the necessary general dev tools by using following:
`sudo yum groupinstall 'Development Tools'`



