# Google Cloud foundations, stage 3: Networking

These tutorials teach the topics of [stage 3 of the Google Cloud foundations learning path](../../../../../learning-paths/gcp-foundations.md#stage-3-networking), one topic at a time. Do them in order: each one uses what the one before it created.

## Before you start

- The [stage 2 tutorials](../stage-2/README.md), with the dev and prod projects
- Billing turned on in both projects. A small VM and Cloud NAT run for part of this stage, which costs a few US dollars at most if you clean up.

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Create a custom VPC](create-a-custom-vpc.md) | VPC | 25 min | Create a network with one subnet, and compare it with the default network |
| 2 | [Write firewall rules](write-firewall-rules.md) | Firewall | 25 min | Allow only the traffic you need, by network tag |
| 3 | [Log in to a private VM through IAP](log-in-through-iap.md) | Admin access | 25 min | Create a VM with no public IP and log in to it over SSH |
| 4 | [Turn on Private Google Access](turn-on-private-google-access.md) | Google services | 15 min | Let a private VM reach Cloud Storage without internet access |
| 5 | [Add Cloud NAT](add-cloud-nat.md) | Outbound traffic | 20 min | Let a private VM install packages, while it stays unreachable from the internet |
| 6 | [Connect managed services privately](connect-managed-services-privately.md) | Managed services | 20 min | Reserve a range for Google services such as Cloud SQL, and connect it to your network |
| 7 | [Create a private DNS zone](create-a-private-dns-zone.md) | Name resolution | 20 min | Give your VM a name that only your network can resolve |
| 8 | [Connect networks across projects](connect-networks-across-projects.md) | Shared networks | 30 min | Peer the dev and prod networks, and learn when to use Shared VPC instead |

## When you finish

- Delete the VM `learn-vm` and the prod network, as the last tutorial explains.
- Keep the dev network `learn-vpc`, its firewall rules, Cloud NAT, the private services range, and the DNS zone. Stage 4 and the [database engineer path](../../../../../learning-paths/gcp-database-engineer.md) use them.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
