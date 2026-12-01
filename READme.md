na_oracle_deploy_iscsi
======================

This Ansible based automation toolkit simplifies and automates Oracle database deployment on NetApp ONTAP with iSCSI protocol. Please refer to relevant ONTAP specific platform Technical Report (TR) or Video for the solution details.


License
-------

By accessing, downloading, installing or using the content in this repository, you agree the terms of the License laid out in [License](license.txt) file.

Note that there are certain restrictions around producing and/or sharing any derivative works with the content in this repository. Please make sure you read the terms of the [License](license.txt) before using the content. If you do not agree to all of the terms, do not access, download or use the content in this repository.

Requirements
------------

    Ansible version: 2.10 and above
    Python 3
    Python libraries:
    netapp-lib
    xmltodict
    jmespath

    ONTAP ASA Cluster: 9.3-9.13

    Oracle Linux 7-8.2
    RHEL 7-8.6

Global Variables - vars.yml
---------------------------

For detailed instructions for running the playbook refer to specific solution Technical Report or TR.

The values below are examples, not credentials. Keep passwords outside the
repository, for example in an Ansible Vault file containing `password`,
`redhat_sub_password`, and `initial_pwd_all`. Pass it after the example
variables so its values override the placeholders:

    ansible-playbook -i hosts 0-all_playbook.yml -u admin -e @vars/vars.yml -e @/secure/path/credentials.yml --ask-vault-pass

The `initial_pwd_all` value is also used for the ASM SYS and ASMSNMP accounts.
Rotate any credentials that have been exposed; removing them from Git history
does not revoke them.

    #############################################################################################################
    ######                 Oracle 19c deployment user configuration variables                              ######
    ######                 Consolidate all variables from ontap, linux and oracle                          ######
    ######                 Created by AJC 10/20/2023                                                       ######
    #############################################################################################################

    #############################################################################################################
    ######                 Ontap env specific config variables                                             ######
    #############################################################################################################

    # Define the ONTAP platform: on-prem, aws_fsx, aws_cvo, etc. (only input parameters that apply to your particular ONTAP platform, following is an example for on-prem ONTAP platform)
    ontap_platform: on-prem

    # ONTAP credentials
    username: "xxxxxxxx"
    password: "xxxxxxxx"


    ###### on-prem platform specific user defined variables ######

    # Oracle SVM iSCSI lif addresses
    ora_iscsi_lif_mgmt:
      - {name: '{{ svm_name }}_mgmt', address: 172.21.253.220, netmask: 255.255.255.0, vlan_name: ora_mgmt, vlan_id: 3509}

    ora_iscsi_lifs_node1:
      - {name: '{{ svm_name }}_lif_1a', address: 172.21.234.221, netmask: 255.255.255.0, vlan_name: ora_iscsi_a, vlan_id: 3490}
      - {name: '{{ svm_name }}_lif_1b', address: 172.21.235.221, netmask: 255.255.255.0, vlan_name: ora_iscsi_b, vlan_id: 3491}
    ora_iscsi_lifs_node2:
      - {name: '{{ svm_name }}_lif_2a', address: 172.21.234.223, netmask: 255.255.255.0, vlan_name: ora_iscsi_a, vlan_id: 3490}
      - {name: '{{ svm_name }}_lif_2b', address: 172.21.235.223, netmask: 255.255.255.0, vlan_name: ora_iscsi_b, vlan_id: 3491}


    #############################################################################################################
    ###                   Linux env specific config variables                                                 ###
    #############################################################################################################

    # RHEL subscription to enable repo
    redhat_sub_username: xxxxxxxx
    redhat_sub_password: "xxxxxxxx"


    #############################################################################################################
    ###                   Oracle DB env specific config variables                                             ###
    #############################################################################################################

    # Database domain name
    db_domain: solutions.netapp.com

    # Set initial password for all required Oracle passwords. Change them after installation.
    initial_pwd_all: xxxxxxxx


Host Variables - host_name.yml
------------------------------
    # User configurable Oracle host specific parameters

    # Database SID. By default, a container DB is created with 3 PDBs within the CDB
    oracle_sid: NTAP1

    # CDB is created with SGA at 75% of memory_limit, MB. Consider how many databases to be hosted on the node and
    # how much ram to be allocated to each DB. The grand total of SGA should not exceed 75% available RAM on node.
    memory_limit: 8192

Execution 
---------
    Run one consolidated playbook or step by step that breaks out into sub playooks that execute Linux, ONTAP, and Oracle task blocks.
    
    Consolidated one playbook:
    ansible-playbook -i hosts 0-all_playbook.yml -u admin -e @vars/vars.yml
    
    Or Step by step as outlined below:
    
    1. Ansible requirements:
    ansible-playbook -i hosts 1-ansible_requirements.yml -u admin -e @vars/vars.yml
    
    2. Linux configuration:
    ansible-playbook -i hosts 2-linux_config.yml -u admin -e @vars/vars.yml
    
    3. ONTAP configuration:
    ansible-playbook -i hosts 3-ontap_config.yml -u admin -e @vars/vars.yml
    
    4. Oracle configuration:
    ansible-playbook -i hosts 4-oracle_config.yml -u admin -e @vars/vars.yml
    
    5. If necessary, reverse the creation of entire environment:
    ansible-playbook -i hosts 5-destroy.yml -u admin -e @vars/vars.yml
    
Author Information
------------------

NetApp Solutions Automation Team
