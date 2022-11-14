Service fabric allows to protect multiple application running on same server due to noisy neighbor problem by putting resource limits.
On Native services available limits are:
- CPU
- Memory
On containers available limits are:
- CPU
- Memory (limit, swap, reservations)
- IOps limits (read/write)
- and more Docker supported limits


In ApplicationMenifest.xml add ServicePackageResourceGovernancePolicy tag. Or ResourceGovernancePolicy with CodePackageRef.