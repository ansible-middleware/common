===========================================
middleware\_automation.common Release Notes
===========================================

.. contents:: Topics

v2.0.0
======

Breaking Changes / Porting Guide
--------------------------------

- Drop unused ``fedora.linux_system_roles`` collection dependency. Consumers that relied on transitive installation of ``fedora.linux_system_roles`` via ``middleware_automation.common`` must add it explicitly to their own ``requirements.yml``. This unblocks using ``community.general`` >= 12.0.0 alongside middleware automation collections such as ``middleware_automation.keycloak``.

v1.2.7
======

Minor Changes
-------------

- AMW-624 common collection spelling and grammar checking for PRs `#50 <https://github.com/ansible-middleware/common/pull/50>`_
- Replace deprecated ansible.module_utils imports `#51 <https://github.com/ansible-middleware/common/pull/51>`_

Breaking Changes / Porting Guide
--------------------------------

- Drop unused ``fedora.linux_system_roles`` collection dependency. Consumers that relied on transitive installation of ``fedora.linux_system_roles`` via ``middleware_automation.common`` must add it explicitly to their own ``requirements.yml``. This unblocks using ``community.general`` >= 12.0.0 alongside middleware automation collections such as ``middleware_automation.keycloak``.

Bugfixes
--------

- AMW-594 Upstream release is failing due to recent rules change `#48 <https://github.com/ansible-middleware/common/pull/48>`_
- AMW-671 jbcs fails with invalid product category `#52 <https://github.com/ansible-middleware/common/pull/52>`_
- Drop unused fedora.linux_system_roles dependency `#46 <https://github.com/ansible-middleware/common/pull/46>`_

v1.2.6
======

v1.2.5
======

Minor Changes
-------------

- Fix xml module compatibility with lxml 5.x `#43 <https://github.com/ansible-middleware/common/pull/43>`_

v1.2.4
======

Major Changes
-------------

- AMW-425 Transition from CSP to Unified Downloads `#38 <https://github.com/ansible-middleware/common/pull/38>`_

v1.2.3
======

Bugfixes
--------

- AMW-441 common collection CI jobs are failing due to some python module `#33 <https://github.com/ansible-middleware/common/pull/33>`_
- common collection CI label is showing no status `#30 <https://github.com/ansible-middleware/common/pull/30>`_

v1.2.2
======

Minor Changes
-------------

- New module ``tail_grep``: string matching in logfiles `#25 <https://github.com/ansible-middleware/common/pull/25>`_

v1.2.1
======

Minor Changes
-------------

- Port ``maven_artifact`` module from community.general `#24 <https://github.com/ansible-middleware/common/pull/24>`_

v1.2.0
======

Major Changes
-------------

- Update minimum ansible version `#22 <https://github.com/ansible-middleware/common/pull/22>`_

Minor Changes
-------------

- Add fedora.linux_system_roles dependency `#23 <https://github.com/ansible-middleware/common/pull/23>`_

v1.1.4
======

Bugfixes
--------

- Ensure compatibility with python 2.7 / ansible 2.9 `#19 <https://github.com/ansible-middleware/common/pull/19>`_

v1.1.3
======

Minor Changes
-------------

- Remove use of Python requests for jbossnetworkapi `#16 <https://github.com/ansible-middleware/common/pull/16>`_

v1.1.2
======

Release Summary
---------------

Internal release

v1.1.1
======

Release Summary
---------------

Internal release

v1.1.0
======

Minor Changes
-------------

- Version sort filter `#9 <https://github.com/ansible-middleware/common/pull/9>`_
- Xml module `#10 <https://github.com/ansible-middleware/common/pull/10>`_

v1.0.2
======

v1.0.1
======

v1.0.0
======

v0.0.1
======

