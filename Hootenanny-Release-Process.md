# Performing a Hootenanny Release
## Requirements
* C2S Account and AWS Keys
* Smoke Test Documentation
* Jenkins Account
* .gpu data
* OSM account
* software packages: make, docker, vagrant, git

### C2S Account and AWS Keys
The release process conducts RPM installs of the Hootenanny source code on a EC2 instance. Therefore, the user installing the RPMs will need a C2S account with EC2 and S3 privileges. A C2S account for unclassified and classified (govcloud) can be provided by Tim O'leary and AWS keys are generated using [gimme-aws-creds](https://github.com/Nike-Inc/gimme-aws-creds).

### Smoke Test Documentation
The steps to perform the smoke test are documented in a shared word document. That file can be found [here](https://mxrgcc.sharepoint.us/sites/D2I-NomeTradecraft/Shared%20Documents/Forms/AllItems.aspx?RootFolder=%2Fsites%2FD2I%2DNomeTradecraft%2FShared%20Documents%2FHoot%20Smoke%20Test%20Resources&FolderCTID=0x0120009B20FDFE1C2FFF4997C4EB8B1D04ACEC)

### Jenkins Account
Jenkins is the CI/CD tool used to run checks and validations against changes to source code. An account is needed on the unclassified [Jenkins instance](http://34.200.183.197:8080) and the classified [Jenkins instance in govcloud](http://18.253.233.67:8080). A POC for obtaining a Jenkins account is Seth Putnam. In order to see the Jenkins landing page, the user's public IP must be whitelisted in the security group attach to each instance.

### .gpu data
The .gpu data enables the user to sign the built RPMs. This data isn't stored anywhere publicly for security reasons and shared among co-works. A POC for the .gpu data is Seth Putname or Justin Bronn.

### OSM user account
Hootenanny oauth authenticates a user account from OSM to access Hootenanny and perform the smoke test. To create a user account go [here](https://www.openstreetmap.org/user/new).

## Checks
The are a number of jenkins jobs that must have succeed before building the RPMs. The Jobs are listed below, and if any show a failure alert the nome-ui, hootenanny, and/or hoot-core team via slack.

**unclassified Jenkins Instance**
<BR>[Hootenanny](http://34.200.183.197:8080/job/Hootenanny/)
<BR>[Hootenanny-rpms](http://34.200.183.197::8080/job/Hootenanny-rpms/)
<BR>[Hootenanny-ui](http://34.200.183.197::8080/job/hootenanny-ui/)
<BR>[hootenanny_valgrind](http://34.200.183.197:8080/job/hootenanny_valgrind/)

**classified Jenkins Instance**
<BR>[hoot-tests](http://18.253.233.67:8080/job/hoot-test/)

## Release Process
1. Confirm with Hootenanny team that the source code master branch is in a good state to cut a release tag
1. Check that the Jenkins jobs have successfully passed
1. After confirming Jenkins jobs passed cut a tag from the master branch. Use [this]() as a template to fill out the tag data. Before clicking publish release, toggle the check box that this tag is a pre-release.
1. Build the RPMs. Documentation on how to do so can be found [here](https://github.com/ngageoint/hootenanny-rpms/blob/master/docs/release.md). Go up to step 4 on this page. If issues occur when building the RPMs reach out to Seth Putnam or Justin Bronn
1. [Create an EC2 instance](https://github.com/ngageoint/hootenanny/wiki/#create-ec2-instance)
1. [Provision the instance to install the built RPMs](https://github.com/ngageoint/hootenanny/wiki/Hootenanny-Release-Process#provision-ec2-instance)
1. Install the RPMs on the EC2 instance `yum -y install hootenanny-autostart`
1. Update Tomcat8 hoot-services.conf file installed from the RPMs `sed -i 's,oauthRedirectURL=http://localhost:8080/login.html,oauthRedirectURL=http://[EC2 public ip]:8080/hootenanny-id/login.html,' /var/lib/tomcat8/webapps/hoot-services/WEB-INF/classes/conf/hoot-services.conf`
1. Restart the Tomcat service `systemctl restart tomcat`
1. Go to the hootenanny landing page and confirm you can login using OSM credentials `http://[EC2 public ip]:8080/hootenanny-id/login.html`
1. Perform the smoke test using the documentation and alert the hootenanny team of success or failures
1. After smoke test passes continue on the [RPM build documentation](https://github.com/ngageoint/hootenanny-rpms/blob/master/docs/release.md) at step 5. Note: signing RPMs require a password shared among co-workers. That password can be obtained by Seth Putnam.
1. Inform Hootenanny team the RPMs have been signed and uploaded to S3
1. Upload the hootenanny source tar to the release page on github. The tar is generated from step 2 in the [RPM build documentation](https://github.com/ngageoint/hootenanny-rpms/blob/master/docs/release.md)
1. Edit the release page, toggle that it's not a pre-release and click 'publish release'

#### Create EC2 Instance
1. log into C2S
1. select EC2 microservice
1. click 'Launch Instance'
1. select AMI 'ami-06cf02a98a61f9f5e' under the Community AMIs tab
1. select instance size m5.2xlarge
1. select network 'nome-dev' then click 'Next: add storage'
1. change Size (GiB) to 40 then click 'Next: add tags'
1. add tags (Name: hootenanny-release-candidate-[version], user: [person doing smoke test], env: testing, group: hootenanny) then click 'Next: Configure Security Group'
1. select security group that grants access to user doing the smoke test and person provisioning the EC2 instance then click 'Review and Launch'
1. review instance details and after confirming the correct details click 'Launch'
1. select a ssh key the user that provisions the EC2 instance holds then click 'launch instance'

#### Provision EC2 Instance
1. ssh to the created EC2 instance `ssh -i [key] centos@[public ip address]`
1. run the following commands in order
```
sudo su
yum -y install epel-release & yum -y update
yum -y install createrepo vim wget
cd /etc/yum.repos.d/
wget https://hoot-repo.s3.amazonaws.com/el7/pgdg95.repo
wget https://hoot-repo.s3.amazonaws.com/el7/deps/release/hoot-deps.repo
cat <<EOF > hoot.repo
[hoot]
name = Hootenanny RPMs
baseurl = file:///usr/src/hoot
enabled = 1
gpgcheck = 0
EOF
mkdir /usr/src/hoot/
```
3. locally scp built rpms to the EC2 instance `scp -i [key] centos@[public ip address]:/tmp/`
4. on the EC2 machine move the built rpms to the /usr/src/hoot directory `sudo mv /tmp/hoot*.rpm /usr/src/hoot/`
5. create the repository metadata `cd /usr/src/hoot && createrepo .`
6. run the following commands and confirm the hootenanny-autostart package is found
```
yum clean all
yum makecache
yum info hootenanny-autostart
```