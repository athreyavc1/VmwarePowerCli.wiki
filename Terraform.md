Welcome to the Terraform Wiki

Download it from here 

https://releases.hashicorp.com/terraform/0.12.25/terraform_0.12.25_darwin_amd64.zip

Create ec2.tf file 

``provider "aws" {``
  ``access_key = "Access Key"``
  ``secret_key = "SECRET"``
  ``region     = "eu-west-2"``
``}``

``resource "aws_instance" "example" {``
  ``ami           = "ami-0cb790308f7591fa6"``
  ``instance_type = "t2.micro"``
``}``
Next is to initialize 

`terraform init `

Next 

`terraform apply `

