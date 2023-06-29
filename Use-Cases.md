This Terraform provider is currently intended for the following use cases:

### Testing of KYPO Sandbox Definitions
Whenever a new commit is pushed to the repository of the SB Definition, pipeline is triggered which builds the sandbox in KYPO CRP, archives the building logs in CI Artifacts, and ideally tests that the Sandbox works as expected. The pipeline can also be triggered periodically, for example once a month.

WIP example at [junior-hacker](https://gitlab.ics.muni.cz/muni-kypo-trainings/games/junior-hacker/-/tree/ci-cd). To use copy files `terraform.tf` and `.gitlab-ci.yml`, modify provider kypo `endpoint` and `client_id` in `terraform.tf`, and set CI/CD secrets `KYPO_USERNAME` and `KYPO_PASSWORD`. 

### Testing of KYPO Images
Similar to testing of KYPO Sandbox Definitions, but the image to be tested needs to be uploaded to OpenStack, and topology definition needs to be updated to use the just uploaded image.

WIP example at [kali](https://gitlab.ics.muni.cz/muni-kypo-images/kali/-/tree/ci-cd), files `terraform.tf` and `.gitlab-ci.yml`.

To use copy files `terraform.tf`, `topology.yml` and `.gitlab-ci.yml`, modify provider kypo `endpoint` and `client_id` in `terraform.tf`, and set CI/CD secrets `KYPO_USERNAME` and `KYPO_PASSWORD`. Move `playbook.yml` to `provisioning/playbook.yml` and set `hosts` to `image-test`.


### Long running build of sandboxes
Terraform can be used to build sandboxes when this build takes a long time. Ideally an option to retry failed sandboxes will be implemented.

Example of such Terraform (will be refactored and improved):
```tf
terraform {
  required_providers {
    kypo = {
      source  = "vydrazde/kypo"
      version = "0.1.0-beta"
    }
  }
}

resource "kypo_sandbox_definition" "example" {
  url = "git@gitlab.ics.muni.cz:muni-kypo-crp/prototypes-and-examples/sandbox-definitions/terraform-provider-testing-definition.git"
  rev = "master"
}

resource "kypo_sandbox_pool" "example" {
  definition = {
    id = kypo_sandbox_definition.example.id
  }
  max_size = var.sandbox_count
}

resource "kypo_sandbox_allocation_unit" "example" {
  pool_id = kypo_sandbox_pool.example.id
  count   = var.sandbox_count
}

variable "sandbox_count" {
  type    = number
  default = 5
}

data "kypo_sandbox_request_output" "user-output" {
  id    = kypo_sandbox_allocation_unit.example[count.index].allocation_request.id
  count = var.sandbox_count
}

data "kypo_sandbox_request_output" "networking-output" {
  id    = kypo_sandbox_allocation_unit.example[count.index].allocation_request.id
  stage = "networking-ansible"
  count = var.sandbox_count
}

data "kypo_sandbox_request_output" "terraform-output" {
  id    = kypo_sandbox_allocation_unit.example[count.index].allocation_request.id
  stage = "terraform"
  count = var.sandbox_count
}

resource "local_file" "user-output" {
  content  = data.kypo_sandbox_request_output.user-output[count.index].result
  filename = "p${kypo_sandbox_pool.example.id}-s${kypo_sandbox_allocation_unit.example[count.index].id}-user-ansible.txt"
  count    = var.sandbox_count
}

resource "local_file" "networking-output" {
  content  = data.kypo_sandbox_request_output.networking-output[count.index].result
  filename = "p${kypo_sandbox_pool.example.id}-s${kypo_sandbox_allocation_unit.example[count.index].id}-networking-ansible.txt"
  count    = var.sandbox_count
}

resource "local_file" "terraform-output" {
  content  = data.kypo_sandbox_request_output.terraform-output[count.index].result
  filename = "p${kypo_sandbox_pool.example.id}-s${kypo_sandbox_allocation_unit.example[count.index].id}-terraform.txt"
  count    = var.sandbox_count
}

resource "null_resource" "check" {
  triggers = {
    stages = join(", ", kypo_sandbox_allocation_unit.example.allocation_request.stages)
  }

  lifecycle {
    postcondition {
      condition     = join(", ", kypo_sandbox_allocation_unit.example.allocation_request.stages) == "FINISHED, FINISHED, FINISHED"
      error_message = "Allocation has finished with errors"
    }
  }
}

```
