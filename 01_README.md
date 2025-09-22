# Dit is de ad-hoc manier:
ansible -i inventory.ini all -a "ping -c 4 {{ ansible_host }}" -u [username]

[WARNING]: Platform linux on host app-server2 is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of
another Python interpreter could change the meaning of that path. See https://docs.ansible.com/ansible-
core/2.18/reference_appendices/interpreter_discovery.html for more information.
app-server2 | CHANGED | rc=0 >>
PING 192.168.1.104 (192.168.1.104) 56(84) bytes of data.
64 bytes from 192.168.1.104: icmp_seq=1 ttl=64 time=0.222 ms
64 bytes from 192.168.1.104: icmp_seq=2 ttl=64 time=0.034 ms
64 bytes from 192.168.1.104: icmp_seq=3 ttl=64 time=0.036 ms
64 bytes from 192.168.1.104: icmp_seq=4 ttl=64 time=0.034 ms

--- 192.168.1.104 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3074ms
rtt min/avg/max/mdev = 0.034/0.081/0.222/0.081 ms
[WARNING]: Platform linux on host database-server1 is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of
another Python interpreter could change the meaning of that path. See https://docs.ansible.com/ansible-
core/2.18/reference_appendices/interpreter_discovery.html for more information.
database-server1 | CHANGED | rc=0 >>
PING 192.168.1.105 (192.168.1.105) 56(84) bytes of data.
64 bytes from 192.168.1.105: icmp_seq=1 ttl=64 time=0.140 ms
64 bytes from 192.168.1.105: icmp_seq=2 ttl=64 time=0.036 ms
64 bytes from 192.168.1.105: icmp_seq=3 ttl=64 time=0.035 ms
64 bytes from 192.168.1.105: icmp_seq=4 ttl=64 time=0.035 ms

--- 192.168.1.105 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3089ms
rtt min/avg/max/mdev = 0.035/0.061/0.140/0.045 ms
[WARNING]: Platform linux on host app-server1 is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of
another Python interpreter could change the meaning of that path. See https://docs.ansible.com/ansible-
core/2.18/reference_appendices/interpreter_discovery.html for more information.
app-server1 | CHANGED | rc=0 >>
PING 192.168.1.106 (192.168.1.106) 56(84) bytes of data.
64 bytes from 192.168.1.106: icmp_seq=1 ttl=64 time=0.196 ms
64 bytes from 192.168.1.106: icmp_seq=2 ttl=64 time=0.034 ms
64 bytes from 192.168.1.106: icmp_seq=3 ttl=64 time=0.037 ms
64 bytes from 192.168.1.106: icmp_seq=4 ttl=64 time=0.035 ms

--- 192.168.1.106 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3094ms
rtt min/avg/max/mdev = 0.034/0.075/0.196/0.069 ms


# Dit is de modele-aanpak:
ansible -i inventory.ini all -m ansible.builtin.ping -u [username]

[WARNING]: Platform linux on host app-server2 is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of
another Python interpreter could change the meaning of that path. See https://docs.ansible.com/ansible-
core/2.18/reference_appendices/interpreter_discovery.html for more information.
app-server2 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.12"
    },
    "changed": false,
    "ping": "pong"
}
[WARNING]: Platform linux on host app-server1 is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of
another Python interpreter could change the meaning of that path. See https://docs.ansible.com/ansible-
core/2.18/reference_appendices/interpreter_discovery.html for more information.
app-server1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.12"
    },
    "changed": false,
    "ping": "pong"
}
[WARNING]: Platform linux on host database-server1 is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of
another Python interpreter could change the meaning of that path. See https://docs.ansible.com/ansible-
core/2.18/reference_appendices/interpreter_discovery.html for more information.
database-server1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.12"
    },
    "changed": false,
    "ping": "pong"
}

# Waarom de module-aanpak de voorkeur heeft
Ansible-modules zijn speciaal ontworpen om taken die veel voorkomen efficiënt uit te voeren. Bij de module-aanpak is er sprake van idempotentie. Dan krijg je garantie dat dezelfde taak meerdere keren uitvoeren niet tot ongewenste wijzigingen leidt. Daarnaast krijg je foutafhandeling en duidelijke rapportage waardoor je beter inzicht hebt in wat er gebeurt en waarom iets mislukt. Bij de ad-hoc manier is de foutafhandeling meer beperkt. Ad-hoc commando's gebruik je meer voor taken die je niet vaak gebruikt, omdat je ze snel kunt uitvoeren. Je hebt er ook geen playbook voor nodig.