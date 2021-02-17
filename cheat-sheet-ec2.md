# <img src="https://cdn.svgporn.com/logos/aws-ec2.svg" alt="EC2 logo" height="48" width="48" /> EC2

EC2 stands for **Elastic Compute Cloud**

## Table of Content

- [Comparison](#comparison)
- [Instance](#instance)
- [Instance Types](#instance-types)

## Comparison

Comparison of the Server/Nodes Components

| **General Virtual Server** | **AWS EC2 Server**          |
| -------------------------- | --------------------------- |
| **Virtual Platform**       | EC2                         |
| **CPU**                    | Instance Type               |
| **Memory**                 | Instance Type               |
| **Disk**                   | EBS                         |
| **NIC**                    | VPC, Subnet, Security Group |
| **OS**                     | AMI                         |

## Instance

- **Instance**
  - <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_Amazon-EC2_Instance_48_Light.svg" alt="Instance Type" height="24" width="24" /> [Instance Type](https://aws.amazon.com/ec2/instance-types/)
  - <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_Amazon-EC2_AMI_Resource_48_Light.svg" alt="Amazon Machine Image" height="24" width="24" /> [Amazon Machine Image - AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
  - <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_Amazon-VPC_Elastic-Network-Adapter_48_Light.svg" alt="Elastic Network Interface" height="24" width="24" /> [Elastic Network Interface - ENI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html)
  - <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_Amazon-Elastic-Block-Store_Multiple-Volumes_48_Light.svg" alt="Elastic Block Storage" height="24" width="24" /> [Elastic Block Storage - EBS](https://aws.amazon.com/ebs/)
- **Connect**
  - <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_Amazon-VPC_Peering-Connection_48_Light.svg" alt="Virtual Private Cloud" height="24" width="24" /> [Virtual Private Cloud - VPC](https://aws.amazon.com/vpc/)
  - <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_AWS-App-Mesh-Mesh_48_Light.svg" alt="Subnet" height="24" width="24" /> [Subnet](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Subnets.html)
- **Access**
  - <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_AWS-Security-Hub_Finding_48_Light.svg" alt="Security Group" height="24" width="24" /> [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
  - <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_AWS-Identity-Access-Management_Long-Term-Security-Credential_48_Light.svg" alt="Key pair" height="24" width="24" /> [Key pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)

## Instance Types

- <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_Amazon-EC2_A1-Instance_48_Light.svg" alt="A1" height="24" width="24" /> General Purpose (A, T)
- <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_Amazon-EC2_C4-Instance_48_Light.svg" alt="C4" height="24" width="24" /> Compute Optimized (C)
- <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_Amazon-EC2_R4-Instance_48_Light.svg" alt="R4" height="24" width="24" /> Memory Optimized (R, X)
- <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_Amazon-EC2_P2-Instance_48_Light.svg" alt="P2" height="24" width="24" /> Accelerated Computing (P, G, F)
- <img src="https://github.com/bromso/school-amazon-aws/blob/master/docs/img/icons/Res_Amazon-EC2_H1-Instance_48_Light.svg" alt="H1" height="24" width="24" /> Storage Optimized (H, I, D)

For more information, please [click here](https://aws.amazon.com/ec2/instance-types/)
