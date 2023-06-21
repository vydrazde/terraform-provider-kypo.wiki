[`client_id`](https://registry.terraform.io/providers/vydrazde/kypo/latest/docs#client_id) is one of the required parameters for using the Terraform KYPO provider when using username and password.

To get this value for your KYPO CRP instance, visit the homepage of the KYPO instance in an anonymous window and open browser developer tools.

![image](https://github.com/vydrazde/terraform-provider-kypo/assets/80331839/60c9f152-e1c7-49e9-a386-80634b1f633a)

Click the `Login with local issuer` button and see the first network request. In this request you can see the `client_id`.

![screenshot](https://github.com/vydrazde/terraform-provider-kypo/assets/80331839/a6a015d4-1e25-4aaa-895f-e265a171732f)
