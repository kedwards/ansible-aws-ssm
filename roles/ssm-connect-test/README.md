# ssm-connect-test

Smoke test for the `aws_ssm` connection,

Playbook: `ssm-connect-test.yml`. Hosts: `ssm_hosts`. Becomes root.

## What it does

1. `ping`, which proves the module payload made the round trip through the SSM
   transfer bucket.
2. `amazon.aws.ec2_metadata_facts`, which proves the instance can reach IMDS.
3. Prints instance id, Name tag, region and availability zone.
4. Runs `whoami` and prints the result, which tells you which user SSM RunAs
   landed as and whether `become` took effect.

The Name tag comes from `ec2_tags.Name`, populated by the `aws_ec2` inventory
plugin. It falls back to `N/A` on an inventory that does not supply tags.

## Variables

None of its own. Everything it needs comes from `group_vars/ssm_hosts.yml`:
the connection plugin, the SSM transfer bucket, and `ansible_aws_ssm_timeout`.

## Usage

```bash
ansible-playbook -i inventory/rch.aws_ec2.yml test.yml \
  -e aws_env=wtf -e aws_region=us-west-2
```

One host:

```bash
ansible-playbook -i inventory/rch.aws_ec2.yml test.yml \
  -e aws_env=wtf -e aws_region=us-west-2 \
  --limit i-0123456789abcdef0
```
