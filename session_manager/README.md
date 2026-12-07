Session Manager 

Step 1 -
#Add AmazonSSMManagedInstanceCore to the Role
```
########################################
# Jump Host Role
########################################
resource "aws_iam_role" "ec2_role" {
  name = "${var.project_name}-${var.environment}-ec2-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17",
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
    }]
  })

  tags = { 
    Name = "${var.project_name}-${var.environment}-ec2-role"
  }
}


resource "aws_iam_role_policy_attachment" "ec2_ssm_managed_instance_core" {
  role       = aws_iam_role.ec2_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}
```

<img width="1452" height="212" alt="image" src="https://github.com/user-attachments/assets/ee45f198-1fa9-49a0-9ac7-92e4063619b2" />


Step 2 - 
#Check policy attached through console 

<img width="3340" height="1676" alt="image" src="https://github.com/user-attachments/assets/bbd5902a-0f27-4e6d-a2fe-5ef0cdae12e7" />


Step 3 -
#Install and verify SSM Agent on ec2

```
#!/bin/bash
mkdir /tmp/ssm
cd /tmp/ssm
wget https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/debian_amd64/amazon-ssm-agent.deb
sudo dpkg -i amazon-ssm-agent.deb
sudo snap services amazon-ssm-agent
sudo systemctl status snap.amazon-ssm-agent.amazon-ssm-agent.service

sudo snap start amazon-ssm-agent
sudo snap restart amazon-ssm-agent
sudo snap services amazon-ssm-agent
```


<img width="3312" height="662" alt="image" src="https://github.com/user-attachments/assets/91830339-ad4a-4071-b3a3-ffe31de10827" />

