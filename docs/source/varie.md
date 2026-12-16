Varie ed eventuali
========================

Comando per trovare tutte le cartelle vuote:
```
find . -type d -empty -print [-delete]
```

Comando per eliminare tutti i file con un certo pattern, escluse le sottocartelle, esclusi i file indicati: 
```
find . -maxdepth 1 -type f -name 'dcgp*' ! -name 'dcgp-env-20261016T1510.csv' -print [-delete]
```

Comando per cercare i file non vuoti, con pattern, in ordine temporale
```
find -maxdepth 1 -type f -name 'boost*' -size +0 -print | sort -n
```

## Collegarsi ai DB


| DB        | IP             |
| --------- | -------------- |
|database_0 | 192.168.253.77 |
|database_1 | 192.168.253.69 |
|database_2 | 192.168.253.72 |

- Accesso a graphs con utente graphs:  
psql -h 192.168.253.77 -U graphs -p 5433 -d graphs

Accesso a graphs con utente airflow:  
- psql -h 192.168.253.77 -U airflow -p 5433 -d graphs

- Accesso a test_db con utente airflow:  
psql -h 192.168.253.77 -p 5433 -U airflow -d testdb  

password in graphs_db.yml

- Accesso a service_db:  
psql -h 192.168.253.77 -p 5434 -U airflow -d airflow  

password in service_db.yml

Decriptarlo con:  
ansible-vault edit playbooks/vars/service_db.yml --vault-password-file playbooks/password.txt

## Creare nuovo db
Per aggiungere un nuovo database postgres a mano (solo per i test, normalmente va fatto tramite ansible)
- accedere ad uno dei nodi database (ssh database_0)
- controllare quale dei 3 nodi è il Leader:  
sudo -u postgres patronictl -c /etc/patroni/18-graphs_db.yml list  
Il file di configurazione deve essere quello del server che ci interessa, in questo caso graphs_db
 - andare sul nodo database indicato come Leader (e.g. ssh database_2)
- accedere a postgres con l'utente postgres  
sudo -u postgres psql -U postgres -p 5433 -d graphs
- creare il db  
CREATE DATABASE testdb OWNER airflow;

## Ansible Vault
### Visualizzare file criptati con ansible vault

per visualizzare il contenuto di un vault su ansible, lanciare un comando del tipo: 
```
ansible-vault edit devel.yml --vault-password-file ../password.txt  
```
dove  
**devel.yml** è il vault e  
**password.txt** è il file con la password

### Criptare file con ansible vault
per criptare un file con vault, lanciare:

```
ansible-vault encrypt --vault-id standard@playbooks/password.txt <file>
```

## Lanciare playbook
Per lanciare un playbook vanno indicati:
- la password di decriptazione per vault
- la lista dei nodi (inventory)
- playbook:

```
ansible-playbook --vault-password-file playbooks/password.txt -i inventories/inventory.yml <playbook>
```