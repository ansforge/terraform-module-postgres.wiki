# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "ovh" {
  source = "git::https://github.com/ansforge/terraform-module-postgres.git?ref=ovh/v1.2.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
|------|---------|
| <a name="provider_ovh"></a> [ovh](#provider\_ovh) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [ovh_cloud_project_database.postgres](https://registry.terraform.io/providers/hashicorp/ovh/latest/docs/resources/cloud_project_database) | resource |
| [ovh_cloud_project_database_postgresql_user.admin_user](https://registry.terraform.io/providers/hashicorp/ovh/latest/docs/resources/cloud_project_database_postgresql_user) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_admin_username"></a> [admin\_username](#input\_admin\_username) | Admin username for the PostgreSQL instance. | `string` | n/a | yes |
| <a name="input_description"></a> [description](#input\_description) | Description of the PostgreSQL instance. | `string` | n/a | yes |
| <a name="input_disk_size"></a> [disk\_size](#input\_disk\_size) | Disk size in Gb for the PostgreSQL instance. | `number` | n/a | yes |
| <a name="input_flavor"></a> [flavor](#input\_flavor) | Flavor for the PostgreSQL instance. | `string` | n/a | yes |
| <a name="input_network_id"></a> [network\_id](#input\_network\_id) | Network ID for the PostgreSQL instance. | `string` | n/a | yes |
| <a name="input_node_count"></a> [node\_count](#input\_node\_count) | Number of nodes for the PostgreSQL instance. | `number` | n/a | yes |
| <a name="input_ovh"></a> [ovh](#input\_ovh) | n/a | <pre>object({<br/>    project_id = string<br/>  })</pre> | n/a | yes |
| <a name="input_plan"></a> [plan](#input\_plan) | Plan for the PostgreSQL instance. | `string` | n/a | yes |
| <a name="input_postgres_version"></a> [postgres\_version](#input\_postgres\_version) | PostgreSQL version. | `string` | n/a | yes |
| <a name="input_service_name"></a> [service\_name](#input\_service\_name) | Service name. | `string` | n/a | yes |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | Subnet ID for the PostgreSQL instance. | `string` | n/a | yes |
| <a name="input_deletion_protection"></a> [deletion\_protection](#input\_deletion\_protection) | Whether to enable deletion protection for the PostgreSQL instance. | `bool` | `true` | no |
| <a name="input_region"></a> [region](#input\_region) | OVH region for the PostgreSQL instance (e.g., 'eu-west-rbx'). | `string` | `"eu-west-rbx"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_admin_password"></a> [admin\_password](#output\_admin\_password) | n/a |
| <a name="output_admin_username"></a> [admin\_username](#output\_admin\_username) | n/a |
| <a name="output_database_id"></a> [database\_id](#output\_database\_id) | n/a |
| <a name="output_database_uri"></a> [database\_uri](#output\_database\_uri) | n/a |

<!-- END_TF_DOCS -->

# Changelog

## `v1.2.0` (2026-02-24)

- :twisted_rightwards_arrows:**[PR #4](https://github.com/ansforge/terraform-module-postgres/pull/4)** - transformation du module legacy
- feat: pour que le module ne soit plus vue en legacy par terraform, il faut supprimer le provider
- feat: suppression de la  variable endpoint utilisé par le provider qui a été supprimé

## `v1.1.0` (2026-02-06)

- :twisted_rightwards_arrows:**[PR #3](https://github.com/ansforge/terraform-module-postgres/pull/3)** - feat: integrate provider
- feat: add OVH variable for endpoint and project ID
- feat: rename versions.tf to providers.tf and add OVH provider configuration

## `v1.0.0` (2026-01-30)

- :twisted_rightwards_arrows:**[PR #2](https://github.com/ansforge/terraform-module-postgres/pull/2)** - feat: export database identifier and project lint
- feat
- style: format code for consistency in main.tf and variables.tf