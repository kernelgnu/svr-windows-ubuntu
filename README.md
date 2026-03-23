# 🖥️ Projeto: Infraestrutura com Ubuntu Server e Windows 10

📅 Data: 22/03/2026

## 📌 Descrição

Este projeto tem como objetivo implementar um ambiente de rede básico
simulando uma infraestrutura corporativa, utilizando:

-   Ubuntu Server como servidor central\
-   Windows 10 como máquina cliente

O servidor fornece serviços essenciais de rede como DHCP, DNS,
compartilhamento de arquivos e acesso remoto.

------------------------------------------------------------------------

## 🎯 Objetivos

-   Configurar um servidor Linux funcional em ambiente de rede\
-   Automatizar distribuição de IP com DHCP\
-   Implementar resolução de nomes com DNS (Bind9)\
-   Criar compartilhamento de arquivos com Samba\
-   Permitir acesso remoto via SSH\
-   Simular um ambiente corporativo básico

------------------------------------------------------------------------

## 🏗️ Arquitetura do Projeto

\[ Windows 10 Client \] ↓ (Rede Interna) ↓ \[ Ubuntu Server \] - DHCP
Server - DNS Server (Bind9) - File Server (Samba) - SSH Server

------------------------------------------------------------------------

## 🖥️ Ambiente Utilizado

### Servidor (Ubuntu Server)

-   IP: 192.168.10.10\
-   Serviços:
    -   isc-dhcp-server\
    -   bind9\
    -   samba\
    -   openssh-server

### Cliente (Windows 10)

-   Configuração de rede via DHCP\
-   Acesso a serviços do servidor

### Rede

-   Tipo: Host-Only ou Internal Network\
-   Sub-rede: 192.168.10.0/24

------------------------------------------------------------------------

## ⚙️ Serviços Configurados

### 📡 DHCP Server

-   Range: 192.168.10.100 -- 192.168.10.200\
-   Gateway: 192.168.10.10\
-   DNS: 192.168.10.10

------------------------------------------------------------------------

### 🌐 DNS Server (Bind9)

-   Domínio: lab.local\
-   Arquivo de zona: /etc/bind/db.lab.local

------------------------------------------------------------------------

### 📂 File Server (Samba)

-   Diretório: /srv/arquivos\
-   Acesso: \\192.168.10.10`\Arquivos  `{=tex}

------------------------------------------------------------------------

### 🔐 SSH Server

ssh usuario@192.168.10.10

------------------------------------------------------------------------

## 🧪 Testes

ping 192.168.10.10\
ipconfig\
nslookup lab.local

------------------------------------------------------------------------

## 🔒 Segurança

-   UFW habilitado\
-   Acesso SSH restrito\
-   Rede isolada

------------------------------------------------------------------------

## 🧠 Conclusão

Projeto base para estudos de infraestrutura, redes e segurança da
informação.
