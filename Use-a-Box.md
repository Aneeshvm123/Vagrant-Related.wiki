# Use a Box

Now you've added a box to Vagrant either by initializing or adding it explicitly, you need to configure your project to use it as a base. Open the Vagrantfile and replace the contents with the following.

`Vagrant.configure("2") do |config|`
  `config.vm.box = "hashicorp/bionic64"`
`end`

The hashicorp/bionic64 in this case must match the name you used to add the box above. This is how Vagrant knows what box to use. If the box was not added before, Vagrant will automatically download and add the box when it is run.

You may specify an explicit version of a box by specifying config.vm.box_version for example:

`Vagrant.configure("2") do |config|`
  `config.vm.box = "hashicorp/bionic64"`
  `config.vm.box_version = "1.0.282"`
`end`

You may also specify the URL to a box directly using config.vm.box_url:

`Vagrant.configure("2") do |config|`
  `config.vm.box = "hashicorp/bionic64"`
  `config.vm.box_url = "https://vagrantcloud.com/hashicorp/bionic64"`
`end`


Find More Boxes: [HashiCorp's Vagrant Cloud box catalog,](https://app.vagrantup.com/boxes/search)