# Portfolio review: Azure landing zone with Terraform

Upstream: [Azure Landing Zones Terraform Accelerator](https://github.com/Azure/alz-terraform-accelerator). These are independent review notes for a sandbox evaluation.

| Review area | Evidence to collect | Block the rollout when |
| --- | --- | --- |
| Tenant and subscription scope | Approved management group tree, subscription inventory and expected tenant ID | A plan targets an unapproved tenant or management group |
| Pipeline identity | Federated identity trust and that identity's scoped assignments | A long-lived secret or tenant-wide role is necessary without a documented exception |
| Policy | Proposed assignments, exemptions, owners, and expected blast radius | A deny policy would block an existing workload without an agreed transition |
| Terraform state | Backend access, state locking and recovery procedure | The team cannot demonstrate recovery or distinguish sandbox from production state |

Review the Terraform plan with platform and security owners before scheduling a pilot. Record the commit SHA, scope and decision. For rollback, assess live state and review a corrective plan before making changes. Rehearse policy removal in the sandbox and verify inherited assignments afterward.
