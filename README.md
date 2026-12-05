## Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | 6.75.0 |

## Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_aws"></a> [aws](#provider\_aws) | 6.75.0 |

## Modules

No modules.

## Resources

| Name | Type |
| ---- | ---- |
| [aws_default_security_group.default](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/default_security_group) | resource |
| [aws_eip.eip_nat_gw_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/eip) | resource |
| [aws_eip.eip_nat_gw_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/eip) | resource |
| [aws_flow_log.example](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/flow_log) | resource |
| [aws_internet_gateway.gw_clc_vpc](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/internet_gateway) | resource |
| [aws_nat_gateway.nat_gw_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/nat_gateway) | resource |
| [aws_nat_gateway.nat_gw_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/nat_gateway) | resource |
| [aws_route_table.private_rt_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table) | resource |
| [aws_route_table.private_rt_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table) | resource |
| [aws_route_table.public_rt](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table) | resource |
| [aws_route_table_association.rt_priv_association_subnet_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table_association) | resource |
| [aws_route_table_association.rt_priv_association_subnet_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table_association) | resource |
| [aws_route_table_association.rt_pub_association_subnet_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table_association) | resource |
| [aws_route_table_association.rt_pub_association_subnet_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table_association) | resource |
| [aws_subnet.private_subnet_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/subnet) | resource |
| [aws_subnet.private_subnet_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/subnet) | resource |
| [aws_subnet.public_subnet_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/subnet) | resource |
| [aws_subnet.public_subnet_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/subnet) | resource |
| [aws_vpc.clc_vpc](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/vpc) | resource |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_env"></a> [env](#input\_env) | n/a | `string` | `"dev"` | no |
| <a name="input_priv_subnet_1a_name"></a> [priv\_subnet\_1a\_name](#input\_priv\_subnet\_1a\_name) | n/a | `string` | `"terraform-private-subnet-1a"` | no |
| <a name="input_priv_subnet_1c_name"></a> [priv\_subnet\_1c\_name](#input\_priv\_subnet\_1c\_name) | n/a | `string` | `"terraform-private-subnet-1c"` | no |
| <a name="input_pub_subnet_1a_name"></a> [pub\_subnet\_1a\_name](#input\_pub\_subnet\_1a\_name) | n/a | `string` | `"terraform-public-subnet-1a"` | no |
| <a name="input_pub_subnet_1c_name"></a> [pub\_subnet\_1c\_name](#input\_pub\_subnet\_1c\_name) | n/a | `string` | `"terraform-public-subnet-1c"` | no |
| <a name="input_vpc_name"></a> [vpc\_name](#input\_vpc\_name) | n/a | `string` | `"terraform-vpc"` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_eip_nat_gw_1a_id"></a> [eip\_nat\_gw\_1a\_id](#output\_eip\_nat\_gw\_1a\_id) | ID (allocation id) do Elastic IP do NAT Gateway 1a |
| <a name="output_eip_nat_gw_1c_id"></a> [eip\_nat\_gw\_1c\_id](#output\_eip\_nat\_gw\_1c\_id) | ID (allocation id) do Elastic IP do NAT Gateway 1c |
| <a name="output_igw_id"></a> [igw\_id](#output\_igw\_id) | ID do Internet Gateway |
| <a name="output_nat_gw_1a_id"></a> [nat\_gw\_1a\_id](#output\_nat\_gw\_1a\_id) | ID do NAT Gateway 1a |
| <a name="output_nat_gw_1c_id"></a> [nat\_gw\_1c\_id](#output\_nat\_gw\_1c\_id) | ID do NAT Gateway 1c |
| <a name="output_private_rt_1a_id"></a> [private\_rt\_1a\_id](#output\_private\_rt\_1a\_id) | ID da route table privada 1a |
| <a name="output_private_rt_1c_id"></a> [private\_rt\_1c\_id](#output\_private\_rt\_1c\_id) | ID da route table privada 1c |
| <a name="output_private_subnet_1a_id"></a> [private\_subnet\_1a\_id](#output\_private\_subnet\_1a\_id) | ID da subnet privada 1a |
| <a name="output_private_subnet_1c_id"></a> [private\_subnet\_1c\_id](#output\_private\_subnet\_1c\_id) | ID da subnet privada 1c |
| <a name="output_public_rt_id"></a> [public\_rt\_id](#output\_public\_rt\_id) | ID da route table publica (compartilhada entre 1a e 1c) |
| <a name="output_public_subnet_1a_id"></a> [public\_subnet\_1a\_id](#output\_public\_subnet\_1a\_id) | ID da subnet publica 1a |
| <a name="output_public_subnet_1c_id"></a> [public\_subnet\_1c\_id](#output\_public\_subnet\_1c\_id) | ID da subnet publica 1c |
| <a name="output_rt_priv_assoc_1a_id"></a> [rt\_priv\_assoc\_1a\_id](#output\_rt\_priv\_assoc\_1a\_id) | ID da associacao da subnet privada 1a com a route table privada 1a |
| <a name="output_rt_priv_assoc_1c_id"></a> [rt\_priv\_assoc\_1c\_id](#output\_rt\_priv\_assoc\_1c\_id) | ID da associacao da subnet privada 1c com a route table privada 1c |
| <a name="output_rt_pub_assoc_1a_id"></a> [rt\_pub\_assoc\_1a\_id](#output\_rt\_pub\_assoc\_1a\_id) | ID da associacao da subnet publica 1a com a route table publica |
| <a name="output_rt_pub_assoc_1c_id"></a> [rt\_pub\_assoc\_1c\_id](#output\_rt\_pub\_assoc\_1c\_id) | ID da associacao da subnet publica 1c com a route table publica |
| <a name="output_vpc_id"></a> [vpc\_id](#output\_vpc\_id) | ID da VPC |

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | 6.75.0 |

## Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_aws"></a> [aws](#provider\_aws) | 6.75.0 |

## Modules

No modules.

## Resources

| Name | Type |
| ---- | ---- |
| [aws_default_security_group.default](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/default_security_group) | resource |
| [aws_eip.eip_nat_gw_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/eip) | resource |
| [aws_eip.eip_nat_gw_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/eip) | resource |
| [aws_flow_log.example](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/flow_log) | resource |
| [aws_internet_gateway.gw_clc_vpc](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/internet_gateway) | resource |
| [aws_nat_gateway.nat_gw_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/nat_gateway) | resource |
| [aws_nat_gateway.nat_gw_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/nat_gateway) | resource |
| [aws_route_table.private_rt_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table) | resource |
| [aws_route_table.private_rt_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table) | resource |
| [aws_route_table.public_rt](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table) | resource |
| [aws_route_table_association.rt_priv_association_subnet_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table_association) | resource |
| [aws_route_table_association.rt_priv_association_subnet_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table_association) | resource |
| [aws_route_table_association.rt_pub_association_subnet_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table_association) | resource |
| [aws_route_table_association.rt_pub_association_subnet_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/route_table_association) | resource |
| [aws_subnet.private_subnet_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/subnet) | resource |
| [aws_subnet.private_subnet_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/subnet) | resource |
| [aws_subnet.public_subnet_1a](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/subnet) | resource |
| [aws_subnet.public_subnet_1c](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/subnet) | resource |
| [aws_vpc.clc_vpc](https://registry.terraform.io/providers/hashicorp/aws/6.75.0/docs/resources/vpc) | resource |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_env"></a> [env](#input\_env) | n/a | `string` | `"dev"` | no |
| <a name="input_priv_subnet_1a_name"></a> [priv\_subnet\_1a\_name](#input\_priv\_subnet\_1a\_name) | n/a | `string` | `"terraform-private-subnet-1a"` | no |
| <a name="input_priv_subnet_1c_name"></a> [priv\_subnet\_1c\_name](#input\_priv\_subnet\_1c\_name) | n/a | `string` | `"terraform-private-subnet-1c"` | no |
| <a name="input_pub_subnet_1a_name"></a> [pub\_subnet\_1a\_name](#input\_pub\_subnet\_1a\_name) | n/a | `string` | `"terraform-public-subnet-1a"` | no |
| <a name="input_pub_subnet_1c_name"></a> [pub\_subnet\_1c\_name](#input\_pub\_subnet\_1c\_name) | n/a | `string` | `"terraform-public-subnet-1c"` | no |
| <a name="input_vpc_name"></a> [vpc\_name](#input\_vpc\_name) | n/a | `string` | `"terraform-vpc"` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_eip_nat_gw_1a_id"></a> [eip\_nat\_gw\_1a\_id](#output\_eip\_nat\_gw\_1a\_id) | ID (allocation id) do Elastic IP do NAT Gateway 1a |
| <a name="output_eip_nat_gw_1c_id"></a> [eip\_nat\_gw\_1c\_id](#output\_eip\_nat\_gw\_1c\_id) | ID (allocation id) do Elastic IP do NAT Gateway 1c |
| <a name="output_igw_id"></a> [igw\_id](#output\_igw\_id) | ID do Internet Gateway |
| <a name="output_nat_gw_1a_id"></a> [nat\_gw\_1a\_id](#output\_nat\_gw\_1a\_id) | ID do NAT Gateway 1a |
| <a name="output_nat_gw_1c_id"></a> [nat\_gw\_1c\_id](#output\_nat\_gw\_1c\_id) | ID do NAT Gateway 1c |
| <a name="output_private_rt_1a_id"></a> [private\_rt\_1a\_id](#output\_private\_rt\_1a\_id) | ID da route table privada 1a |
| <a name="output_private_rt_1c_id"></a> [private\_rt\_1c\_id](#output\_private\_rt\_1c\_id) | ID da route table privada 1c |
| <a name="output_private_subnet_1a_id"></a> [private\_subnet\_1a\_id](#output\_private\_subnet\_1a\_id) | ID da subnet privada 1a |
| <a name="output_private_subnet_1c_id"></a> [private\_subnet\_1c\_id](#output\_private\_subnet\_1c\_id) | ID da subnet privada 1c |
| <a name="output_public_rt_id"></a> [public\_rt\_id](#output\_public\_rt\_id) | ID da route table publica (compartilhada entre 1a e 1c) |
| <a name="output_public_subnet_1a_id"></a> [public\_subnet\_1a\_id](#output\_public\_subnet\_1a\_id) | ID da subnet publica 1a |
| <a name="output_public_subnet_1c_id"></a> [public\_subnet\_1c\_id](#output\_public\_subnet\_1c\_id) | ID da subnet publica 1c |
| <a name="output_rt_priv_assoc_1a_id"></a> [rt\_priv\_assoc\_1a\_id](#output\_rt\_priv\_assoc\_1a\_id) | ID da associacao da subnet privada 1a com a route table privada 1a |
| <a name="output_rt_priv_assoc_1c_id"></a> [rt\_priv\_assoc\_1c\_id](#output\_rt\_priv\_assoc\_1c\_id) | ID da associacao da subnet privada 1c com a route table privada 1c |
| <a name="output_rt_pub_assoc_1a_id"></a> [rt\_pub\_assoc\_1a\_id](#output\_rt\_pub\_assoc\_1a\_id) | ID da associacao da subnet publica 1a com a route table publica |
| <a name="output_rt_pub_assoc_1c_id"></a> [rt\_pub\_assoc\_1c\_id](#output\_rt\_pub\_assoc\_1c\_id) | ID da associacao da subnet publica 1c com a route table publica |
| <a name="output_vpc_id"></a> [vpc\_id](#output\_vpc\_id) | ID da VPC |
<!-- END_TF_DOCS -->