This Terraform provider is currently intended for the following use cases:

### Testing of KYPO Sandbox Definitions
Whenever a new commit is pushed to the repository of the SB Definition, pipeline is triggered which builds the sandbox in KYPO CRP and archives the building logs in CI Artifacts. The pipeline can also be triggered periodically, for example once a month.

See [example](https://gitlab.ics.muni.cz/muni-kypo-images/ci-cd-virtual-images/-/tree/master/examples/sandbox).

### Testing of KYPO Images
Similar to testing of KYPO Sandbox Definitions, but the image to be tested needs to be uploaded to OpenStack, and topology definition needs to be updated to use the just uploaded image.

See [example](https://gitlab.ics.muni.cz/muni-kypo-images/ci-cd-virtual-images/-/tree/master/examples/image).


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
