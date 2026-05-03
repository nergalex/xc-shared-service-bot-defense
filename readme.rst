XC Bot Defense as a Shared service
####################################################################

F5 Distributed Cloud (XC) allows to insert any container based service in the data-path,
named **Container as a Service** (CaaS).
The article `ToDo <https://f5-k8s-ctfd.docs.emea.f5se.com/en/latest/class8/module2/module2.html>`_ describe the High Level Design of the CaaS **Bot Defense** that enables a Bot Protection for your Web applications without.

.. image:: ./_pictures/design.png
   :align: center
   :width: 700
   :alt: vK8S

This repository describes *How To Deploy* it with an Ansible role.

.. contents:: Contents
    :local:


Pre-requisites
*****************************************
1. **XC Service Credential**: Create a Service Credential with admin right level on namespaces System, Shared and Applications. Doc `here <https://my.f5.com/manage/s/article/K000147166>`_.
2. **XC blindfold secret**: Encrypt a shared Secret to authenticate traffic from F5 XC on you Origin Service. Vulnerability a SaaS offer is described `here <https://cybersecuritynews.com/waf-vulnerability-in-akamai-cloudflare-and-imperva/>`_. Secret encryption is done by using F5 Blindfold patent, doc `here <https://docs.cloud.f5.com/docs-v2/multi-cloud-network-connect/how-to/adv-security/blindfold-tls-certs>`_.
3. **NGINX+ license**: Because jwt module is only available for Enterprise grade NGINX instances, download from your `MyF5 <https://account.f5.com/myf5>`_ your NGINX+ license (key, crt, jwt). Replace the files in the ``./xc/files/`` folder.
4. **Bot Infrastructure FQDNs**: Ask F5 support to create your Bot Infrastructures for DEV and PROD environments

Meaning of the headers set in the configuration
*************************************************************
XC LBs and NGINX are sharing information through headers listed below.

Except from client F5 Bot Defense Connector (vK8S workload), any traffic with ``x-bd``  header present is denied by the Service Policy ``filter-http``.
# ToDo: add service policy creation + reference to app in the template
When ``x-bd`` is absent in the request, then the application LB forwards the request to F5 Bot Defense Connector service.


1. Shared Service "CaaS Bot Defense"
*****************************************

Build your licensed NGINX image
=========================================
Build the Docker file `here <https://github.com/nergalex/docker-bot-defense-nginx-connector>`_
and Push the image to your private Container Registry.

Ansible playbooks: ``./playbooks/roles/xc/tasks``: ``build_nginx_oidc_image.yaml`` ; ``push_image.yaml``

.. code-block:: yaml

    extra_build_distri: ubuntu
    extra_build_name: nginx-plus-agent-v3


Configure F5 XC
=========================================
Deploy a "CaaS Bot Defense" as a Shared Service for other Application namespaces, i.e. not isolated.

Ansible playbook: ``./playbooks/roles/xc/tasks/create_vk8s_nginx_connector.yaml``

==============================================  =============================================
variable                                        Description
==============================================  =============================================
``extra_build_name``                            image tag
``extra_namespace``                             targeted namespace that hosts the CaaS
``extra_nginx_agent_server_token``              NGIXN One token
``extra_volterra.tenant.full``                  long tenant name
``extra_volterra.tenant.short``                 short tenant name
``extra_volterra.token``                        Service Credential >> API token
``stats_acr_login_server``                      Container Registry FQDN
``stats_acr_password``                          Container Registry credential
``stats_acr_username``                          Container Registry credential
==============================================  =============================================

2. Deploy an Application protected by "CaaS Bot Defense"
**********************************************************
Ansible playbook: ``./playbooks/roles/xc/taskscreate_vk8s_nginx_oidc.yaml``

==============================================  =============================================
variable                                        Description
==============================================  =============================================
``extra_app.domain``                            DNS zone
``extra_app.name``                              FQDN to publish = name + domain
``extra_app.origin_dns``                        FQDN of the origin server
``extra_my_idp``                                Selected IdP that will secure access
``extra_namespace_app``                         Namespace of the app
``extra_namespace_shared_services``             Namespace of the CaaS Bot Defense
``extra_shared_secret_blindfold``               Shared secret between App and F5 XC
``extra_virtual_site``                          ``RE`` or ``CE`` that hosts the CaaS
``extra_volterra.tenant.full``                  long tenant name
``extra_volterra.tenant.short``                 short tenant name
``extra_volterra.token``                        Service Credential >> API token
==============================================  =============================================



