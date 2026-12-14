# a-lambada-function-to-all-resources-

skopeo inspect --raw docker://docker.io/istio/examples-bookinfo-reviews-v1:1.20.3 | jq '.manifests[].platform'

find ~ -name "*.png" 2>/dev/null


<img src="{{ url_for('static', filename='uploads/cart-icon.png') }}"

docker compose down



docker compose down

docker compose down

LOWER LETTERS
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

resource "aws_instance" "foo" {
  provider = aws.west

module "ec2_instance" {
  source = "./modules/ec2_instance"
}

output "instance_id" {
  description = "ID of the EC2 instance"
  value       = aws_instance.web.id
}

variable "instance_type" {
  type        = string
  description = "EC2 instance type for the web server"
  default     = "t2.micro"

"VPC", "INTERNET GATEWAY", "SUBNETS SAME WAY PUBLIC and Private INFRONT", "Elastic IPs default for Natgateway/ Natgateway", "Routable",  "association routable and subnetid", always with quotes unless pass a variable

variable "cidr_block" {
  default = "10.0.0.0/16"
}

variable "cidr_blockpublic1" {
  default = "10.0.1.0/24"
}

variable "cidr_blockpublic2" {
  default = "10.0.2.0/24"
}

variable "cidr_blockprivate1" {
  default = "10.0.10.0/24"
}

variable "cidr_blockprivate2" {
  default = "10.0.11.0/24"
}

variable "public_ipv4_pool" {
  default = "ipv4pool-ec2-012345"
}


docker compose build --no-cache


docker compose up -d



