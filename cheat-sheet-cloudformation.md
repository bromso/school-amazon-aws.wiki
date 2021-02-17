# Cloudformation

- Cloudformation is a template that describes all the resources on your AWS that creates your infrastructure, such as EC2, RDS etc. Also all of the resources that deals with provisioning & configuration.
- You do not need to keep track of how different resources depend on each other and in what order they must be provisioned, Cloudformation keeps track all of that automatically.

## Pros with Cloudformation

- Simplifies the provisioning of your infrastructure
- Facilitates replication
- Version management all changes
- Share code with colleagues and build on the work of others

## How Cloudformation is structured

### Templates

Is the template of text/code that describes the infrastructure.

### Stacks

Is the actual infratructure.

## Cloudformation Templates Anatomy

| **Name**                      | **Value**                              |
| ----------------------------- | -------------------------------------- |
| **AWSTemplateFormatVersion:** | "version date"                         |
| **Description:**              | The purpose of the template            |
| **Metadata:**                 |                                        |
| **Parameters:**               | ~ Variables, eg. key pair              |
| **Mappings:**                 |                                        |
| **Conditions:**               |                                        |
| **Transform:**                |                                        |
| **Resources:**                | eg. Security Group, Load balancer, EC2 |
| **Output:**                   |                                        |

## Syntax for Cloudformation

- JSON
- YAML
  - Easier
  - Allows commenting
  - Indentation matters
  - Always use \<space\>, **NEVER** \<tab\>
  - YAML is made for humans

### JSON Empty Template

```json
{
  "AWSTemplateFormatVersion" : "version date",

  "Description" : "JSON string",

  "Metadata" : {
    template metadata
  },

  "Parameters" : {
    set of parameters
  },

  "Rules" : {
    set of rules
  },

  "Mappings" : {
    set of mappings
  },

  "Conditions" : {
    set of conditions
  },

  "Transform" : {
    set of transforms
  },

  "Resources" : {
    set of resources
  },

  "Outputs" : {
    set of outputs
  }
}
```

### YAML Empty Template

```yaml
---
AWSTemplateFormatVersion:
	"version date"

Description:
	String

Metadata:
	template metadata

Parameters:
	set of parameters

Rules:
	set of rules

Mappings:
	set of mappings

Conditions:
	set of conditions

Transform:
	set of transforms

Resources:
	set of resources

Outputs:
	set of outputs
```

- For more information, please [click here](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html)

### AWS CLI Cloudformation

```bash
aws cloudformation create-stack --stack-name DemoStack --template-body file://ec2_demo.yaml
```

The output should be something like this:

```bash
{
    "StackId": "arn:aws:cloudformation:eu-west-1:511771597145:stack/Demostack/22919880-6f86-11eb-a058-0a17753c677d"
}
```

- For more information on how to create-stack by using AWS CLI Cloudformation, please [click here](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/create-stack.html)

To delete a stack:

```bash
aws cloudformation delete-stack --stack-name DemoStack
```

- For more information on how to delete-stack by using AWS CLI Cloudformation, please [click here](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/delete-stack.html)
