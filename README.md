

# Terraform EC2 Instance with Key Pair and User Data

## Purpose
This project demonstrates how to use Terraform to automate the launch of an EC2 instance on AWS, generate a downloadable key pair, and execute a user data script to install and configure Apache HTTP server.



## Project Steps

### 1. Script Configuration

Begin by writing your Terraform configuration to:
- Set the AWS region.
- Create an EC2 key pair using your public key.
- Define a security group to allow SSH (port 22) and HTTP (port 80) access.

![1. Script Configuration](./img/1.%20script%20config.jpg)



### 2. Continue Configuration

Add resources for the security group and EC2 instance.  
Specify the AMI, instance type, key pair, security group, and subnet.

![2. Continue Configuration](./img/2.%20continue%20config.jpg)



### 3. Initialize Terraform

Run the following command to initialize your Terraform project:

```sh
terraform init
```

![3. Terraform Init](./img/3.%20terraform%20init.jpg)



### 4. Create/Verify Public Key Pair

Ensure you have a valid SSH public key (e.g., `id_rsa.pub`) in your `.ssh` directory.

![4. Public Key Pair](./img/4.%20public%20keypair.jpg)



### 5. Update Configuration

Update your Terraform script to use the correct public key path and subnet ID.

![5. Updated Config](./img/5.%20updated%20config.jpg)



### 6. Apply Terraform

Run the following command to create resources:

```sh
terraform apply
```

![6. Terraform Apply](./img/6,%20terraform%20apply.jpg)



### 7. Key Pair Creation

Terraform creates the EC2 key pair resource.

![7. Key Pair](./img/7.%20key%20pair.jpg)



### 8. Error Handling

If you encounter errors (e.g., missing subnet), review the error message and update your configuration accordingly.

![8. Error](./img/8.%20error.jpg)



### 9. Specify Subnet

Add the correct subnet ID to your EC2 resource.

![9. Subnet](./img/9.%20subnet.jpg)



### 10. Apply Again

Re-run `terraform apply` after fixing configuration issues.

![10. Apply Again](./img/10.%20apply%20again.jpg)



### 11. Output

Terraform will output the public IP of your EC2 instance.

![11. Output](./img/11.%20output.jpg)



### 12. Instance Created

Verify that your EC2 instance is running in the AWS Console.

![12. Instance Created](./img/12.%20instance%20createad.jpg)



### 13. Access Web Server

Open the public IP in your browser to see the "Hello World" message from Apache.

![13. Hello World](./img/13.%20hello%20world.jpg)



## Notes

- Make sure your AWS CLI is configured with valid credentials.
- Use an appropriate AMI for your region.
- Restrict security group access for production use.
- Destroy resources when done:
  ```sh
  terraform destroy
  ```



## Troubleshooting

- If you get a subnet error, ensure you specify a valid subnet ID from your AWS account.
- If your public key is missing, generate one using `ssh-keygen`.


