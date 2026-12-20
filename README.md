# terraform-aws-cognito-userpool

Terraform module to create an Amazon Cognito user pool with sensible defaults,
plus an optional domain and resource servers.

## Features

- Admin-only sign-up, strict passwords and deletion protection by default
- Optional Cognito domain, or your own, with managed login or the hosted UI
- Resource servers with custom OAuth scopes for your APIs
- Passwordless sign-in with one-time codes or passkeys on Essentials or Plus
- MFA with authenticator apps, and SMS through a role the module creates
- Lambda triggers, including custom email and SMS senders

## Usage

```hcl
module "cognito_userpool" {
  source = "github.com/cruxstack/terraform-aws-cognito-userpool?ref=v1.x.x"

  name = "example"
}
```

Without `name`, the pool is named `idp-` and a random suffix. See
[`examples/complete`](examples/complete) for a pool with a domain and a
resource server.

## Inputs

This module also accepts the [`cloudposse/label/null`](https://registry.terraform.io/modules/cloudposse/label/null/latest) context inputs, such as `name`, `tags` and `context`.

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| `user_pool_tier` | Feature plan of the userpool. Must be one of `LITE`, `ESSENTIALS`, or `PLUS`. When `null`, AWS picks the tier. | `string` | `null` | no |
| `deletion_protection` | When `true`, it prevents accidental deletion of your userpool. Before you can delete a userpool that you have protected against deletion, you must set this to `false`. | `bool` | `true` | no |
| `username_attributes` | Specifies whether email addresses or phone numbers can be specified as usernames when a user signs up. Conflicts with `alias_attributes`. | `list(string)` | `null` | no |
| `alias_attributes` | Attributes supported as an alias for this userpool. Possible values: phone_number, email, or preferred_username. Conflicts with `username_attributes`. | `list(string)` | `[]` | no |
| `username_config` | Configuration for usernames. Setting `case_sensitive` specifies whether username case sensitivity will be applied for all users in the userpool through Cognito APIs. | `object` | `{}` | no |
| `auto_verified_attributes` | The attributes to be auto-verified. Possible values: `email`, `phone_number`. | `list(string)` | `[]` | no |
| `sign_in_policy` | Sign-in policy of the userpool. `allowed_first_auth_factors` accepts `PASSWORD`, `EMAIL_OTP`, `SMS_OTP`, and `WEB_AUTHN`; factors other than `PASSWORD` require a `user_pool_tier` of `ESSENTIALS` or `PLUS`. When empty, AWS keeps its default. | `object` | `{}` | no |
| `password_policy` | A container for information about the userpool password policy. | `object` | `{}` | no |
| `mfa_config` | Set to enable multi-factor authentication. Must be one of the following values: `ON`, `OFF`, or `OPTIONAL`. | `string` | `"OFF"` | no |
| `software_token_mfa_config` | Configuration for software token multi-factor authentication. | `object` | `{}` | no |
| `recovery_mechanisms` | List of account recovery options. | `list(string)` | `[]` | no |
| `device_config` | The configuration for the userpool's device tracking. | `object` | `{}` | no |
| `admin_create_user_config` | The configuration for AdminCreateUser requests. | `object` | `{}` | no |
| `user_attribute_schemas` | Map of all user attribute schemas. The key is the attribute name. | `map(object)` | `{}` | no |
| `user_attribute_update_settings` | Configuration block for user attribute update settings. | `object` | `{}` | no |
| `email_config` | Email configuration of the userpool. | `object` | `{}` | no |
| `sms_config` | Configuration for SMS. | `object` | `{}` | no |
| `verification_message_template` | Configuration for verification message templates. | `object` | `{}` | no |
| `domain` | Domain to assign to the userpool. Set `managed_login_version` to `2` for managed login or `1` for the classic hosted UI. Managed login requires the `ESSENTIALS` or `PLUS` userpool tier. | `object` | `{}` | no |
| `resource_servers` | Map of resource server configurations. Each resource server defines custom OAuth scopes for an API. | `map(object)` | `{}` | no |
| `lambda_config` | Configuration of any AWS Lambda triggers associated with the userpool. | `object` | `{}` | no |
| `userpool_add_ons` | Configuration block for userpool add-ons to enable userpool advanced security mode features. | `object` | `{}` | no |

See the [registry](https://registry.terraform.io/modules/cruxstack/cognito-userpool/aws/latest?tab=inputs)
for every input.

## Outputs

| Name | Description |
| --- | --- |
| `arn` | ARN of the userpool. |
| `creation_date` | Date the userpool was created. |
| `endpoint` | Endpoint name of the userpool. |
| `id` | ID of the userpool. |
| `last_modified_date` | Date the userpool was last modified. |
| `name` | Name of the userpool. |
| `resource_servers` | Map of resource servers with their identifiers and scope identifiers. |

## License

Apache-2.0. See [LICENSE](LICENSE).
