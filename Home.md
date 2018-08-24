# How to run the tasks
0. Buy a domain name from [godaddy.com](godaddy.com) and acquire a pair of API key and secret key from the [website](https://developer.godaddy.com/)

1. Download the project to local system with
      * `git clone git@github.com:maochuanli/spark-aws-vpc.git` OR
      * `curl https://github.com/maochuanli/spark-aws-vpc/archive/master.zip --output spark-aws-vpc.zip && unzip spark-aws-vpc.zip`
2. Install latest python, ansible and required packages
      * For debian/ubuntu: `sudo apt install -y python ansible boto boto3` 
      * For redhat/centos: `sudo yum -y python ansible boto boto3`
3. Open a linux terminal and set the following environment variables for the ansible tasks:
      ```
    export AWS_ACCESS_KEY=you_aws_key
    export AWS_SECRET_KEY=your_aws_secret
    export GODADDY_ACCESS_KEY=your_godaddy_key
    export GODADDY_SECRET_KEY=your_godaddy_secret
      ```
4. Execute the Ansible task for creating the VPC infrastructure and EC2 instance
   * `$> ~/spark-aws-vpc/run.sh create`
   * **Notice:** besides the above 4 variables, all other variables defined in the default.vars.yml file could be customized on the command such as:
   * `$> ~/spark-aws-vpc/run.sh create -vvvv -e region=us-east-2 -e vpc_cidr=10.240.0.0/20 -e domain_host_name=guo.place`

5. Execute the Ansible task for Set up the EC2 instance, the Apache web server and the Django web application
   * `$> ~/spark-aws-vpc/run.sh setupweb`

6. Access the new web server with the given domain name: [http://guo.place](http://guo.place), the request will be automatially redirected by apache to a secure connection https://guo.place

7. Execute the Ansible task for destroying everyting
   * `$> ~/spark-aws-vpc/run.sh destroy`
