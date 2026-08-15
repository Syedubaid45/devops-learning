# Vagrant

My first hands-on topic in my DevOps learning journey.

## Why I Started with Vagrant

Before learning Vagrant, I set up virtual machines manually using VirtualBox.

After that, I learned how Vagrant can be used to create and manage virtual machines through configuration.

This helped me understand the difference between setting up an environment manually and automating the environment setup.

## What I Practiced

- Set up virtual machines manually using VirtualBox
- Created Vagrant environments
- Initialized Vagrant projects
- Worked with `Vagrantfile`
- Started virtual machines using Vagrant
- Connected to virtual machines using SSH
- Checked VM status
- Reloaded Vagrant environments
- Stopped virtual machines
- Destroyed virtual machines
- Worked with Ubuntu and CentOS environments

## Vagrant Commands Practiced

| Command | Purpose |
|---|---|
| `vagrant init` | Initializes a new Vagrant environment and creates a `Vagrantfile` |
| `vagrant up` | Creates and starts the Vagrant virtual machine |
| `vagrant ssh` | Connects to the running Vagrant virtual machine through SSH |
| `vagrant status` | Shows the current status of the Vagrant virtual machine |
| `vagrant halt` | Stops the running virtual machine |
| `vagrant reload` | Restarts the virtual machine and reloads the Vagrant configuration |
| `vagrant destroy` | Removes the Vagrant virtual machine |

## Environments

### Ubuntu

Created and managed an Ubuntu virtual machine using Vagrant.

Configuration:

`./ubuntu/Vagrantfile`

### CentOS

Created and managed a CentOS virtual machine using Vagrant.

Configuration:

`./centos/Vagrantfile`

## Basic Workflow

```text
Vagrantfile
     ↓
   Vagrant
     ↓
  VirtualBox
     ↓
 Linux VM
     ↓
   SSH
```

## Manual Setup vs Vagrant

### Manual Setup

```text
VirtualBox
    ↓
Create VM
    ↓
Configure VM
    ↓
Start VM
    ↓
Connect to Linux
```

### Vagrant

```text
Vagrantfile
    ↓
vagrant up
    ↓
VirtualBox
    ↓
Linux VM
    ↓
vagrant ssh
```

The Vagrant approach allows the environment configuration to be defined in a `Vagrantfile`, making it easier to recreate and manage the environment.

## Key Learning

The main thing I learned from this exercise is that environment setup does not always have to be done manually.

Vagrant allows the environment to be defined as configuration and provides commands to create, start, stop, reload, connect to, and destroy the virtual machine.

This introduced me to the idea of managing infrastructure through configuration, which is an important concept in DevOps.

## Repository Structure

```text
01-vagrant/
├── README.md
├── centos/
│   └── Vagrantfile
└── ubuntu/
    └── Vagrantfile
```

## Next

Continue learning Linux and practice working with the Linux command line.
