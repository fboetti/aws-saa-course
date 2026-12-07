# AWS CloudFormation

**Infrastructure as code**: declare resources in a **YAML/JSON template**, deploy as a **stack**. Free; you pay for the resources.

> Exam shortcut: "**repeatable / consistent environments**", "**IaC**", "**delete all resources with one command**", "**multi-account/Region deployment**" -> **CloudFormation** (+ **StackSets**). "**Use real programming languages**" -> **CDK**.

## Concepts

- **Template** sections: `Parameters`, `Mappings`, `Conditions`, `Resources` (**required**), `Outputs`.
- **Stack**: deployed unit. **Delete stack = delete its resources** (respecting `DeletionPolicy`: `Retain`, `Snapshot`, `Delete`).
- **Change sets**: preview changes before update.
- **Drift detection**: finds manual changes outside CloudFormation.
- **StackSets**: deploy stacks to **many accounts and Regions** (with Organizations).
- **Nested stacks** / **cross-stack references** (`Export` / `Fn::ImportValue`).
- **Rollback** on failure (default); **stack policy** protects resources from updates.
- **Helper scripts / `cfn-init`**, **`CreationPolicy`/`cfn-signal`** to wait for EC2 bootstrapping.
- Intrinsic functions: `!Ref`, `!GetAtt`, `!Sub`, `!FindInMap`, `!ImportValue`.

## Related

- **CDK**: write Python/TS, synthesizes to CloudFormation (see root [README](../../README.md)).
- **SAM**: serverless shorthand transform (`AWS::Serverless-2016-10-31`), see [Lambda](../Lambda/README.md).
- **Terraform**: third-party alternative (see [infra](../../infra/README.md)).
- [ServiceCatalog](../ServiceCatalog/README.md) publishes approved CloudFormation templates.
- Tip for labs: define each lab in a stack and **delete the stack** at the end to avoid charges.
