## Creating the build server 
* Install the required packages with `yum -y install rpmbuild make gcc git`
* Make the proper directories `mkdir -p /root/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}`
* Set the default build path `echo '%_topdir %(echo $HOME)/rpmbuild' > ~/.rpmmacros`

## Creating an RPM from source (in this case from Nicole's Hello World c program)
* Pull the spec file from github `curl https://raw.githubusercontent.com/nic-instruction/NTI-320/master/rpm-info/hello_world_from_source/hello.spec > /root/rpmbuild/SPECS/`
* Pull the bash script that will get copied to /etc/profile.d/ `curl https://raw.githubusercontent.com/nic-instruction/NTI-320/master/rpm-info/hello_world_from_source/helloworld.sh > /root/rpmbuild/SOURCES`
* Kick off the build with the command `rpmbuild -v -bb --clean SPECS/hello.spec`
* Install the rpm with `yum install ./hellowordl-0.1-1.el7.centos.x86_64.rpm`