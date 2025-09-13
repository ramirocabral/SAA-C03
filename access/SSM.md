![[Pasted image 20221030220736.png]]
# Systems Manager Session Manager

## TLDR
Instead of using SSH or Instance Connect you can use the Session Manager to access your [[EC2]] Instances. Also simplifies access to machines in private subnets.

- Allows to start shell on [[EC2]] and on premise servers.
- No SSH port open needed.
- No bastion host needed.
- No SSH keys needed.
- Runs on Linux, Windows or Mac .
- Send session log data to [[S3]] or [[CloudWatch]] .
- Shell is open from [[SystemsManager]] to [[EC2]] and is herby locked within AWS.