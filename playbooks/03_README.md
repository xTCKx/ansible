Playbook draaien commando:
ansible-playbook -i inventory.ini playbooks/03_multi_group.yml

Output voorbeeld:
PLAY [app] *****************************************************************************************************************************************************************

TASK [Gathering Facts] *****************************************************************************************************************************************************
[WARNING]: Platform linux on host app-server1 is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of another Python interpreter
could change the meaning of that path. See https://docs.ansible.com/ansible-core/2.18/reference_appendices/interpreter_discovery.html for more information.
ok: [app-server1]
[WARNING]: Platform linux on host app-server2 is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of another Python interpreter
could change the meaning of that path. See https://docs.ansible.com/ansible-core/2.18/reference_appendices/interpreter_discovery.html for more information.
ok: [app-server2]

TASK [Install chrony] ******************************************************************************************************************************************************
changed: [app-server2]
changed: [app-server1]

TASK [Ensure chrony is started] ********************************************************************************************************************************************
[WARNING]: The service (chrony) is actually an init script but the system is managed by systemd
changed: [app-server1]
changed: [app-server2]

PLAY [db] ******************************************************************************************************************************************************************

TASK [Gathering Facts] *****************************************************************************************************************************************************
[WARNING]: Platform linux on host database-server1 is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of another Python interpreter
could change the meaning of that path. See https://docs.ansible.com/ansible-core/2.18/reference_appendices/interpreter_discovery.html for more information.
ok: [database-server1]

TASK [Install curl] ********************************************************************************************************************************************************
changed: [database-server1]

PLAY RECAP *****************************************************************************************************************************************************************
app-server1                : ok=3    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
app-server2                : ok=3    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
database-server1           : ok=2    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0  


# Uitleg variabelen
## Voor de hostgroep app
app_package: chrony -Installeer het pakket chrony geïnstalleerd.
app_package_state: present -Hiermee wordt gezorgd dat het pakket chrony aanwezig is op het systeem.
app_service_name: chrony -Hiermee wordt de servicenaam ingesteld op chrony.
app_service_state: started -Hiermee wordt de service chrony gestart.
app_service_enabled: yes -Hiermee wordt de service chrony automatisch gestart wanneer het systeem is opgestart.

## Voor de hostgroep db
db_package: curl -Hiermee wordt het pakket curl geinstalleerd.
db_package_state: present -Hiermee wordt gezorgd dat het pakket curl aanwezig is op het systeem.