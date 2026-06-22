ansible-role-{{ cookiecutter.role_name }}
=========

{{ cookiecutter.description }}

Requirements
------------

Any pre-requisites that may not be covered by Ansible itself or the role should be mentioned here.

Role Variables
--------------

A description of the settable variables for this role should go here, including any variables that are in defaults/main.yml, vars/main.yml, and any variables that can/should be set via parameters to the role.

Dependencies
------------

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

Example Playbook
----------------

    - hosts: servers
      roles:
         - role: {{ cookiecutter.namespace }}.{{ cookiecutter.role_name }}
           vars: {}

Testing
-------

Molecule runs inside a project venv (`ansible-core`, not the `ansible`
meta-package) to avoid the "Another version of X was found installed"
warnings. Use the Makefile targets so the venv is always created and used:

    make test       # full create → converge → idempotence → verify → destroy
    make converge   # create + converge only
    make verify     # run the verify playbook
    make lint       # ansible-lint + yamllint
    make destroy    # tear down the instance

### Choosing the test image (`MOLECULE_DISTRO`)

The platform image is `afreisinger/docker-${MOLECULE_DISTRO:-ubuntu2404-aws}-ansible`.
`MOLECULE_DISTRO` selects which published image to pull; it defaults to
`ubuntu2404-aws`. Override it to test against another distro image:

    MOLECULE_DISTRO=ubuntu2404-aws make test   # default
    MOLECULE_DISTRO=ubuntu2204-aws make test   # another published image

The value must match a tag that exists for `afreisinger/docker-<distro>-ansible`
on Docker Hub, otherwise `create` fails with a 404 on image pull.

CI runs the same sequence via `.github/workflows/molecule.yml`, where the
`distro` matrix sets `MOLECULE_DISTRO`. The Docker driver needs
`community.docker`, which is installed explicitly there because it is not a
role dependency.

License
-------

MIT


Author Information
------------------

© {{ cookiecutter.author }} {{ cookiecutter.year }}
