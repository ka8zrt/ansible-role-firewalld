firewalld
=========

This is an ansible role for configuring firewalld on systems based on RHEL 9
and later, aggregating group/host variables to do so..

Requirements
------------
This role has been developed using Ansible 2.20, and presently only works with
RHEL/Rocky 9.x and later, as well as Fedora Core and other releases using the
firewall-cmd.

It also requires creating a variable, `firewalld_ipnetzones`, set in
`group_vars/all`. This can either in a single file (optionally with the `.yml`
or `.yaml` extension), or by creating a directory of that name, and adding a
file to be sourced there. This latter method is what I prefer for this
particular group. A sample of this file can be found as `vars/ipnetzones.yml`
in the body of the role.

To simplify things for the user, this role uses variables which ultimately
define a list of allowed ports and services, and compares against the ports and
services gathered from the current configuration of the target, determining
which ones need to be enabled, and which ones need to be disabled, by using set
operations to determine those details.

Role Variables
--------------

```yaml
    ipnetzones: {...}
```

This is the variable which must be set at the system level, which is a list of
dictionaries defining characteristics which are the default for each subnet on
which target hosts my reside. This is determined by looking at the
`ansible_facts.default_ipv4.network` variable and using it as an index. See
`var/ipnetzones.yml` for a sample of the specific details needed for each
network.

```yaml
    firewalld_host_ports_*: []
```

These variables are freeform set of variables, all starting with the string
`firewalld_host_ports_` with some extension. They each are a list of the ports
which are supposed to be allowed ingress by `firewalld`. Each entry takes the
form of "port/protocol", and the list is aggregated from the contents of
variables of the form `firewalld_host_ports_*`, in reverse alphabetical order,
so that `firewalld_host_ports_`, intended for host specific ports, is the last
one aggregated, and are aggregated into `firewalld_host_ports`. Presently,
there is no way to override the list in the host specific (or other) list to
remove a port added earlier. That may come later.

For this variable, as well as for `firewalld_host_services_`, my personal
preference is to define a group for each host service group
(e.g. `docker_servers`, `jenkins_servers`, `ldap_servers` and `web_servers`),
and for each group, have a file in which there is say
`firewalld_host_port_docker` or `firewalld_host_port_ldap`. This allows for a
large set of variables with meaningful names which will not collide, and with
`firewalld_host_port_` in a host specifice file, can be aggregated to form the
full list of ports or services to enable.

```yaml
    firewalld_host_services_*: []
```

This is a group of variables all starting with `firewalld_host_services_`, which
are defined in either in the host or group variables (see `host_vars/*` and
`group_vars/*`), and are lists of service names as used by `firewall-cmd`. They
are queried from `varnames`, and aggregated in reverse alphabetical order, so
that the variable `firewalld_host_services_` itself can be used for host
specific services. Presently, there is no way to override the list in the host
specific list to remove a service added earlier. That may come later.

```yaml
firewalld_protected_services:
  - ssh
```

A list of services which will always be enabled, to protect access to the
host. This is merged in with `firewalld_host_services` during the merge process.

```yaml
    firewalld_host_zone:
```

This variable is normally undefined, but allows for the `host_vars` file for the
target to override the zone defined in the `firewalld_zone` element of each
subnet's dictionary.

### Internal Variables

The following are the internal variables used.

```yaml
    my_ipnetzone
```

This is the current ipnetzone as determined from indexing `firewalld_ipnetzones`
with `ansible_facts.default_ipv4.network`.

```yaml
    my_firewall
```

This is the current facts gathered about `firewalld`, used as a "quick
reference" and for more concise fact expressions.

```yaml
    firewalld_target_services
```

This is the target services determined from the `ipnetzone`.

```yaml
    firewalld_target_zone
```

This is the target for what the `ipnetzone` says our host zone should be in its
`firewalld_zone` member, which can be overridden by `firewalld_host_zone`.

```yaml
    my_network_zone
```

This is a secondary zone looked up from `ipnetzone` using the `zone` member. I
had a reason I added it at the time, perhaps for a different but related role,
but I cannot remember why now, so don't depend on it to be used or usable in the
future.

```yaml
    firewalld_current_default_zone
```

This is the current default zone as determined from the facts gathered about `firewalld`.

```yaml
    firewalld_current_services
```

This is a list of services currently enabled in `firewalld` on the target
host. It will be used to tell us what to add and delete, when combined with...

```yaml
    firewalld_host_services
```

This is the aggregated list of all services which are to be enabled on the host
when we are done.

Files
-----

This role includes a number of XML files which define the ports for additional
services not defined by default by the OS distribution. They are provided as
examples, and will be copied over to `/usr/lib/firewalld/services` on the target
host, to be used in the services/ports to be enabled on the host.

Dependencies
------------

- cinnion.gather_facts

  This role requires the custom fact script `firewalld.fact` to be installed and
  the local facts refreshed. This is in the `cinnion.gather_facts` role, and the
  file is installed by using its `pre-tasks.yml` task file.

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

```yaml
---
# Playbook for firewalld role
- hosts: all

  roles:
    - role: firewalld
```

License
-------

BSD-3-Clause

Author Information
------------------

This role was created 2019 March 12 by [Douglas Wade Needham](https://www.ka8zrt.com).

# Local Variables:
# mode: markdown
# indent-tabs-mode: nil
# markdown-list-indent-width: 4
# tab-width: 4
# fill-column: 80
# truncate-lines: t
# eval: (add-hook 'before-save-hook #'delete-trailing-whitespace nil t)
# End:
