# Vagrant Commands

Bring up a virtual machine
`vagrant up`

SSH into the machine
`vagrant ssh`

This command will drop you into a full-fledged SSH session. Go ahead and interact with the machine and do whatever you want. Although it may be tempting, be careful about rm -rf /, since Vagrant shares a directory at **/vagrant** with the directory on the host containing your Vagrantfile, and this can delete all those files. Shared folders will be covered in the next section.

Take a moment to think what just happened: With just one line of configuration and one command in your terminal, we brought up a fully functional, SSH accessible virtual machine. Cool.

Terminate the SSH session with CTRL+D, or by logging out.

`vagrant@vagrant:~$ logout`
`Connection to 127.0.0.1 closed.`

Destroy the machine
Once you're back on your host machine, stop the machine that Vagrant is managing and remove all the resources created during the machine-creation process. When prompted, confirm with a yes.

`vagrant destroy`

Remove the box
The vagrant destroy command does not remove the downloaded box file. List your box files
`vagrant box list`

Remove the box file with the remove subcommand, providing the name of your box.
`vagrant box remove hashicorp/bionic64`