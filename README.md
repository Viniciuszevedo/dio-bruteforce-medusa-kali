# Simulação de Ataques de Força Bruta e Auditoria de Autenticação com Medusa e Kali Linux

Projeto prático desenvolvido para o desafio de cibersegurança da **DIO**, com foco na compreensão teórica e operacional de ataques contra mecanismos de autenticação (**FTP**, **formulários web / DVWA** e **SMB**), além de boas práticas defensivas e de mitigação.

> **Aviso Ético e Legal:** Todo o conteúdo, comandos e cenários descritos neste repositório têm finalidade estritamente educacional e de auditoria de segurança em ambientes isolados e autorizados (como redes *Host-Only* no VirtualBox com máquinas vulneráveis de laboratório).

---

## Sumário
1. [Visão Geral e Objetivos](#1-visão-geral-e-objetivos)
2. [Arquitetura e Configuração do Ambiente](#2-arquitetura-e-configuração-do-ambiente)
3. [Fundamentação Teórica](#3-fundamentação-teórica)
4. [Cenários Práticos e Comandos com Medusa](#4-cenários-práticos-e-comandos-com-medusa)
   - [4.1 Força Bruta em FTP](#41-força-bruta-em-ftp)
   - [4.2 Automação em Formulário Web (DVWA)](#42-automação-em-formulário-web-dvwa)
   - [4.3 Password Spraying e Enumeração em SMB](#43-password-spraying-e-enumeração-em-smb)
5. [Validação de Resultados e Evidências](#5-validação-de-resultados-e-evidências)
6. [Recomendações de Mitigação e Defesa](#6-recomendações-de-mitigação-e-defesa)
7. [Estrutura do Repositório](#7-estrutura-do-repositório)

---

## 1. Visão Geral e Objetivos

Mecanismos de autenticação mal configurados, senhas fracas e ausência de controles contra automação continuam sendo vetores frequentes de acesso inicial. Este projeto reúne:

* A fundamentação sobre diferentes modalidades de tentativa de credenciais e pós-exploração.
* A estrutura de comandos e parâmetros do **Medusa** para cenários em **FTP**, **aplicações web (DVWA)** e **SMB**.
* Medidas técnicas e operacionais para reduzir a superfície de ataque e detectar tentativas abusivas.

---

## 2. Arquitetura e Configuração do Ambiente

* **Máquina Atacante:** Kali Linux (VirtualBox)
* **Máquina / Serviços Alvo:** Metasploitable 2 e aplicação **DVWA** (*Damn Vulnerable Web Application*)
* **Isolamento de Rede:** Rede interna / *Host-Only* no VirtualBox, garantindo que o tráfego de testes permaneça restrito ao laboratório local.
* **Reconhecimento Inicial (Exemplo com Nmap):**
  ```bash
  nmap -sS -sV -p 21,80,139,445 <IP_ALVO>
