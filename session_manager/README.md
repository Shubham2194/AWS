Session Manager 

Step 1 -
Add AmazonSSMManagedInstanceCore to the Role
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
