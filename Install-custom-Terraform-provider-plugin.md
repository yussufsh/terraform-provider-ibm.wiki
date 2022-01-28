### Steps

We will be setting up IBM Cloud provider plugin on a local machine.

1. Update the version in your Terraform configurations to use the custom version, see [example below](#sample-terraform-provider-configuration).
1. Download/Extract the version of the plugin binary to your local machine as per the OS platform.
1. Create a directory path eg: `plugin/registry.terraform.io/ibm-cloud/ibm/1.99.5/windows_amd64/`. Where, `1.99.5` is the version and `windows_amd64` is the platform like `darwin_amd64`, `linux_amd64`, `linux_arm`, `windows_amd64`, etc..
1. Move the binary to above created directory.
1. To load the custom binary run: `terraform init -plugin-dir plugin/ -upgrade`
1. Now you can start applying your configuration using `terraform apply` command.


### Sample Terraform provider configuration:

```
terraform {
  required_providers {
    ibm = {
      source = "IBM-Cloud/ibm"
      version = "1.99.5"
    }
  }
}
```

### Environment variables for using the staging Power IAAS environment.
```
# To use staging IAM service.
export IBMCLOUD_IAM_API_ENDPOINT=https://iam.test.cloud.ibm.com

# To setup up the API key of your staging environment.
export IC_API_KEY="<your key>"

# To set the staging API gateway endpoint; Replace 'dal' with your region.
export IBMCLOUD_PI_API_ENDPOINT="dal.power-iaas.test.cloud.ibm.com"
```
