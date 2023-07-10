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
```hcl
terraform {
  required_providers {
    kypo = {
      source  = "vydrazde/kypo"
      version = ">= 0.1.0"
    }
  }
}

provider "kypo" {
  endpoint  = "your.kypo.ex"
  client_id = "xxx"
}

module "sandbox" {
  source        = "vydrazde/sandbox/kypo"
  project_url   = "gitlab.ics.muni.cz/muni-kypo-trainings/games/junior-hacker"
  rev           = "master"
  sandbox_count = 2
  pool_size     = 10
}
```
