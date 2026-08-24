# Ansible SSM Automation

Target hosts are reached over AWS Systems Manager, so nothing here needs SSH, a bastion, or an inbound security group rule.

## Roles

| Role | Playbook | Runs on | Purpose |
| --- | --- | --- | --- |
| [ssm-connection-test](roles/ssm-connect-test/README.md) | `test.yml` | `ssm_hosts` | Proves SSM reachability and command execution before a real run |

## Local setup

Control node needs python 3.12 or newer and the AWS Session Manager plugin.

```bash
python3 -m venv ~/.venv/security
~/.venv/security/bin/pip install -r requirements.txt
~/.venv/security/bin/ansible-galaxy collection install -r requirements.yml --force
```

`--force` is not optional. The `ansible` package bundles its own copy of
`amazon.aws`, and without the flag galaxy leaves that copy in place. The pin in
`requirements.yml` is 11.3.0 because 11.4.0 breaks the `aws_ssm` connection on
RHEL and Amazon Linux targets ([amazon.aws#3032](https://github.com/ansible-collections/amazon.aws/issues/3032)).
If fact gathering hangs and then times out, check this first:

```bash
ansible-galaxy collection list amazon.aws
```

Session Manager plugin, if `command -v session-manager-plugin` comes up empty:

```bash
# https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html
curl -sO "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb"
sudo dpkg -i session-manager-plugin.deb
```

Then log in to the target account however you normally do, so that
`aws sts get-caller-identity` answers.

## Inventory

`inventory/cloud.aws_ec2.yml` builds the host list from EC2 with the `aws_ec2`
plugin. Hosts are named by instance id, filtered to running instances tagged
`Application=Engine`, and all land in the `ssm_hosts` group. Tags come through
as `ec2_tags`, so `ec2_tags.Name` gives you the instances.

Two extra-vars are required on every fleet run, because
`group_vars/ssm_hosts.yml` builds the SSM transfer bucket name from them:

```bash
environment=wtf
region=us-west-2

ansible-inventory --graph -e aws_env=${environment} -e aws_region=${region}
```

The bucket resolves to `cloud-ansible-ssm-<aws_env>-<aws_region>`. The
`aws_ssm` connection plugin uses it to move module payloads to and from the
targets, and the connection fails at init without it.

## Running

Connectivity first. If this does not pass, nothing below will:

```bash
cd ansible

environment=wtf
region=us-west-2

ansible-playbook ssm-connect-test.yml \
  -i inventory/cloud.aws_ec2.yml \
  -e aws_env=${environment} -e aws_region=${region}
```


Useful flags: `--limit` to narrow to one instance id or a `tag_Name_*` group,
`--check` for a dry run, `-e output_mode=local` to keep scan output on the host
instead of uploading, and `-vvvv` when an SSM connection misbehaves (that level
prints the plugin's marker waits and per-command durations).
