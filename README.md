# Cookiecutter — Ansible Role AWS

Cookiecutter template for Ansible roles targeting AWS Ubuntu Noble (24.04) environments.

## Usage

```bash
cookiecutter ./ansible-role-aws-cookiecutter
```

## Variables

| Variable      | Default             | Description              |
|---------------|---------------------|--------------------------|
| `namespace`   | `afreisinger`       | Ansible Galaxy namespace |
| `role_name`   | `aws_role`          | Role name                |
| `author`      | `Adrián Freisinger` | Author name              |
| `description` | `Ansible role for AWS` | Role description      |
| `year`        | `2026`              | Copyright year           |

## Molecule

Uses Docker driver with `afreisinger/docker-ubuntu2404-ansible` image (Ubuntu Noble 24.04).

```bash
cd ansible-role-<role_name>
molecule test
```
