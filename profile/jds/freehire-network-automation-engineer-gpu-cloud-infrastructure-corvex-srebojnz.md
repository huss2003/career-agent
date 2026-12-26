# Network Automation Engineer, GPU Cloud Infrastructure — Corvex

Posted: 2026-12-25
Location: Afghanistan, Albania, Algeria, American Samoa, Andorra, Angola, Anguilla, Antarctica, Antigua and Barbuda, Argentina, Armenia, Aruba, Australia, Austria, Azerbaijan, Bahamas, Bahrain, Bangladesh, Barbados, Belarus, Belgium, Belize, Benin, Bermuda, Bhutan, Bolivia, Bonaire, Sint Eustatius and Saba, Bosnia and Herzegovina, Botswana, Bouvet Island, Brazil, British Indian Ocean Territory, Brunei Darussalam, Bulgaria, Burkina Faso, Burundi, Cabo Verde, Cambodia, Cameroon, Canada, Cayman Islands, Central African Republic, Chad, Chile, China, Christmas Island, Cocos (Keeling) Islands, Colombia, Comoros, Congo, Congo, The Democratic Republic of the, Cook Islands, Costa Rica, Croatia, Cuba, Curaçao, Cyprus, Czechia, Côte d'Ivoire, Denmark, Djibouti, Dominica, Dominican Republic, Ecuador, Egypt, El Salvador, Equatorial Guinea, Eritrea, Estonia, Eswatini, Ethiopia, Falkland Islands (Malvinas), Faroe Islands, Fiji, Finland, France, French Guiana, French Polynesia, French Southern Territories, Gabon, Gambia, Georgia, Germany, Ghana, Gibraltar, Greece, Greenland, Grenada, Guadeloupe, Guam, Guatemala, Guernsey, Guinea, Guinea-Bissau, Guyana, Haiti, Heard Island and McDonald Islands, Holy See (Vatican City State), Honduras, Hong Kong, Hungary, Iceland, India, Indonesia, Iran, Iraq, Ireland, Isle of Man, Israel, Italy, Jamaica, Japan, Jersey, Jordan, Kazakhstan, Kenya, Kiribati, Kosovo, Kuwait, Kyrgyzstan, Lao People's Democratic Republic, Latvia, Lebanon, Lesotho, Liberia, Libya, Liechtenstein, Lithuania, Luxembourg, Macao, Madagascar, Malawi, Malaysia, Maldives, Mali, Malta, Marshall Islands, Martinique, Mauritania, Mauritius, Mayotte, Mexico, Micronesia, Federated States of, Moldova, Monaco, Mongolia, Montenegro, Montserrat, Morocco, Mozambique, Myanmar, Namibia, Nauru, Nepal, Netherlands, New Caledonia, New Zealand, Nicaragua, Niger, Nigeria, Niue, Norfolk Island, North Macedonia, Northern Mariana Islands, Norway, Oman, Pakistan, Palau, Palestine, State of, Panama, Papua New Guinea, Paraguay, Peru, Philippines, Pitcairn, Poland, Portugal, Puerto Rico, Qatar, Romania, Russian Federation, Rwanda, Réunion, Saint Barthélemy, Saint Helena, Ascension and Tristan da Cunha, Saint Kitts and Nevis, Saint Lucia, Saint Martin (French part), Saint Pierre and Miquelon, Saint Vincent and the Grenadines, Samoa, San Marino, Sao Tome and Principe, Saudi Arabia, Senegal, Serbia, Seychelles, Sierra Leone, Singapore, Sint Maarten (Dutch part), Slovakia, Slovenia, Solomon Islands, Somalia, South Africa, South Korea, South Sudan, Spain, Sri Lanka, Sudan, Suriname, Svalbard and Jan Mayen, Sweden, Switzerland, Syrian Arab Republic, Taiwan, Tajikistan, Tanzania, Thailand, Timor-Leste, Togo, Tokelau, Tonga, Trinidad and Tobago, Tunisia, Turkey, Turkmenistan, Turks and Caicos Islands, Tuvalu, Uganda, Ukraine, United Arab Emirates, United Kingdom, United States, United States Minor Outlying Islands, Uruguay, Uzbekistan, Vanuatu, Venezuela, Vietnam, Virgin Islands, British, Virgin Islands, U.S., Wallis and Futuna, Western Sahara, Yemen, Zambia, Zimbabwe, Åland Islands · Work mode: remote
Apply (source): 
freehire page: https://freehire.me/jobs/network-automation-engineer-gpu-cloud-infrastructure-corvex-srebojnz

### The role

We're hiring a Network Automation Engineer to make our network build itself. Your job is to turn a rack of freshly cabled switches into a validated, production-ready fabric with as little human typing as possible: zero-touch provisioning, Day 0 bring-up, and config deployment driven from Git.

This is a hands-on engineering role at the center of a fast-moving buildout: multi-site data centers, new NVIDIA and AMD GPU clusters, and a greenfield cloud platform with automation-first network design.

This is a software role that happens to live in the network. You'll write and own the code, pipelines, and source-of-truth integrations that build and change our fabrics across Juniper edge routing and firewalling, to leaf-spine fabrics on to the RDMA fabrics that make large-scale training and inference possible. You'll spend as much time in automation and code as on the CLI.

### What you'll own

- Zero-touch provisioning (ZTP) for every switch and router we deploy: DHCP/ONIE/ZTP workflows, image management, and the bootstrap path from power-on to first managed config
- Day 0 bring-up of new sites and clusters: automated fabric buildout, cabling and LLDP validation against the intended design, and acceptance checks before capacity is handed to customers
- GitOps config deployment: device configs rendered from templates and a source of truth, reviewed as pull requests, tested in CI, and pushed to the network through automated pipelines with dry-run, diff, and rollback
- NetBox as the network source of truth, and the integrations that keep design intent, IPAM, cabling, and live device state in sync
- SDN automation on our new cloud platform, including the glue code between NetBox and our provisioning stack
- Day 1 and Day 2 automation: config drift detection, compliance checks, software upgrades, and safe, repeatable change workflows
- Automated validation of the GPU fabric: RoCEv2 and InfiniBand configuration (PFC/ECN, congestion control, Pkey partitioning) codified and verified rather than hand-tuned
- Network tooling and test environments: virtual labs (containerlab or similar) and pre-production checks so changes are proven before they touch production
- Documentation and runbooks for everything you automate, written so both engineers and AI agents can use them

### What we're looking for

### Required

- 7+ years in network engineering, network automation, or infrastructure software, with at least 3 years building network automation used in production
- Strong Python: you write maintainable, tested code (pytest, typing, packaging), not just one-off scripts
- Hands-on ZTP and Day 0 automation experience: DHCP options, ONIE and/or vendor ZTP, image staging, and bootstrapping large numbers of devices without console access
- Git-driven config management: Jinja2 templating, config rendering from a source of truth, and deploying network changes through CI/CD pipelines (GitHub Actions, GitLab CI, or similar)
- Production experience with Ansible and Terraform for network or infrastructure automation, plus solid Bash
- Experience with network device APIs and automation libraries: NETCONF, gNMI, REST, Nornir, NAPALM, Netmiko, PyEZ, or equivalent
- Working experience with NetBox or a comparable network source of truth, including its API
- Solid networking fundamentals: TCP/IP, BGP, VLANs, VXLAN/EVPN, and leaf-spine data center design, deep enough to know what your automation is doing and what can go wrong
- Hands-on experience with NVIDIA/Mellanox Cumulus Linux, Drivenets, and/or Juniper Junos
- Comfortable debugging at the packet and metrics level (tcpdump, Wireshark, Prometheus, Grafana) when automation and reality disagree
- Willingness to travel to data centers for buildouts
- Clear, direct written communication; much of our team and work is async

### Strongly preferred

- Experience automating GPU/HPC network fabrics at scale: RDMA over InfiniBand and RoCEv2, ConnectX, BlueField, Spectrum, Quantum, or UFM
- SDN and network-automation platforms
- Network testing and validation tooling: Batfish, pyATS, Suzieq, containerlab, or similar
- Go, or another compiled language, for building network tooling and services
- Streaming telemetry (gNMI/OpenConfig) feeding Prometheus or similar
- Kubernetes and running automation as services (controllers, operators, or webhook-driven pipelines)
- Bare-metal provisioning experience
- OpenStack/OVN networking, or standing up SDN on a greenfield cloud platform
- Exposure to NVIDIA and AMD GPU platforms and their scale-out networking
- Experience operating under SOC 2 and/or HIPAA, including change control that auditors are happy with

### How we work

- We're remote-first across AMER, EMEA, and APAC time zones
- We write things down: designs, runbooks, change records, post-mortems
- We use AI tooling heavily in day-to-day operations and expect everyone to be fluent with it and to help us get more leverage from it
- We ship, we debug, we iterate. We don't process-engineer our way around problems that need to be solved

### AI as a force multiplier

We're making a deliberate bet that AI changes the shape of infrastructure teams, and networking is no exception. We're already running Claude Code for SRE and network operations, MCP servers exposing Jira, NetBox, and Checkmk, and an active effort to turn tribal network knowledge into AI-consumable formats ( and files, structured schemas, and clean documentation).

As we build the new cloud platform and stand up automation, we want someone who will lean into this: using agents to draft and refactor device automation, generate and validate configurations, triage alerts, and compress the work of investigation and documentation. We want someone who drives this, not someone who tolerates it because it's in the JD. If your reaction to this is "finally, a team that's serious about this," we should talk.

### What success looks like

- **First 30 days:** You've mapped how our network gets built and changed today, end to end, from rack delivery to production. You've shadowed at least one buildout, reviewed our existing automation and NetBox data, and identified the two or three manual steps most worth eliminating.
- **First 90 days:** You've shipped a working ZTP and Day 0 pipeline for at least one switch platform, and config changes for a meaningful slice of the fabric are deployed from Git through CI rather than by hand.
- **First 6 months:** New sites and clusters come online from power-on to validated fabric with minimal manual work. Git is the source of every network change, drift is caught automatically, repeat network incidents are down, and Netris-driven workflows are the default rather than the exception.

Skills tagged by freehire: agentic-ai, ai, ansible, api, automation, bash, bgp, bootstrap, ci-cd, claude-code, cli, cloud, dhcp, evpn, git, github, github-actions, gitlab, gitlab-ci, gitops, gpu, grafana, hipaa, hpc, infiniband, jira, juniper, kubernetes, linux, mcp, networking, openstack, prometheus, pytest, python, rdma, sdn, soc-2, sre, tcp-ip, terraform, vlan, vxlan, wireshark