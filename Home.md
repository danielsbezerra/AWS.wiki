Welcome to the AWS wiki!

# To access your instance:

Open an SSH client. Locate your private key file (<file>.pem). The wizard automatically detects the key you used to launch the instance. Your key must not be publicly viewable for SSH to work. Use this command if needed:

chmod 400 jenkins-instance.pem

Connect to your instance using its Public DNS:

<public-dns>.compute-1.amazonaws.com

Example:
ssh -i "jenkins-instance.pem" ubuntu@ec2-35-170-244-90.compute-1.amazonaws.com

Please note that in most cases the username above will be correct, however please ensure that you read your AMI usage instructions to ensure that the AMI owner has not changed the default AMI username.

If you need any assistance connecting to your instance, please see our connection documentation.