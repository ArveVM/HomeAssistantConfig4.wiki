


- Modify external access 
  - secrets.yaml:   
    - HA_internal_url:
    - HA_external_url:
  - GUI: Settings / System / Network / HomeAssistantURL - update 'internet' to actual HA external URL  (leave local Network automatic)






restore to test (planned steps - need further details! )
(current requriement is sqllite db on both systems)

- backup prod (or use nightly backup)
- restore/unpack backup to folder (mapped to pc or within unraid

- cleanup HA-test2
  - delete avm_yaml-folder 
  - delete database
- start moving data from bck to HA-test2
  - avm_yaml-folder 
  - database

.. or is it more suitable to delete all appdata and restore ??


HACS?   https://hacs.xyz/docs/setup/download/


