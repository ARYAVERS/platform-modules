# AWS VPC Platform Module

This module wraps the community `terraform-aws-modules/vpc/aws` module, providing a standardized VPC configuration for the platform.

## Usage

```hcl
module "vpc" {
  source = "./vpc"

  name = "my-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = true

  tags = {
    Environment = "dev"
  }
}
```

## Inputs and Outputs

See the source code for the full list of inputs and outputs supported by this wrapper. Default configurations include NAT Gateway enabled.
