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


  3. Fundamentação Teórica
Modalidades de Força Bruta
Ataque de Dicionário: Utiliza uma wordlist pré-definida de palavras ou senhas comuns para testar acessos de forma mais rápida que a combinação aleatória pura.

Força Bruta Pura (Permutação): Testa sistematicamente combinações de caracteres; oferece ampla cobertura teórica, mas exige alto tempo e poder computacional conforme o tamanho e complexidade da senha.

Ataque Híbrido: Combina palavras base de dicionário com variações (números, caracteres especiais, capitalização ou concatenação de termos).

Password Spraying vs. Credential Stuffing
Password Spraying: Testa poucas senhas frequentes ou prováveis (ex.: 123456, Admin@123, Mudar123) contra várias contas de usuário, evitando disparar bloqueios por excesso de tentativas em uma única conta.

Credential Stuffing: Testa pares usuario:senha vazados anteriormente em outros serviços, explorando o hábito de reutilização de senhas pelos usuários.

Contexto de Exploração e Pós-Exploração
Em testes de intrusão mais amplos, após a obtenção de acesso ou abertura de sessão (como em fluxos com msfconsole e Meterpreter), a fase de pós-exploração avalia o alcance do comprometimento — incluindo coleta de informações do sistema, transferência de arquivos (download / upload), migração de processos (migrate para um PID mais estável) e análise de escalonamento de privilégios.

4. Cenários Práticos e Comandos com Medusa
Substitua <IP_ALVO>, <USUARIO>, <ARQUIVO_USUARIOS> e <ARQUIVO_SENHAS> pelos valores correspondentes ao seu laboratório.

4.1 Força Bruta em FTP
Avalia a exposição do serviço FTP (porta 21) a tentativas automatizadas de login utilizando uma lista de senhas:

Bash
medusa -h <IP_ALVO> -u <USUARIO> -P wordlists/passwords.txt -M ftp -t 4
-h <IP_ALVO>: endereço IP do host alvo.

-u <USUARIO>: usuário único a ser testado.

-P wordlists/passwords.txt: caminho da wordlist de senhas.

-M ftp: módulo de serviço FTP.

-t 4: número de threads concorrentes (ajustável conforme estabilidade do alvo).

4.2 Automação em Formulário Web (DVWA)
Em aplicações web como o DVWA, ataques automatizados via formulário HTTP exigem identificar corretamente o método (POST ou GET), o caminho do formulário de login, os nomes dos campos de usuário e senha e a string que indica falha de autenticação:

Bash
medusa -h <IP_ALVO> -u admin -P wordlists/passwords.txt -M http \
  -m DIR:/dvwa/login.php \
  -m FORM:username \
  -m PASS:password \
  -m DENY:"Login failed"
Observação: Em aplicações protegidas por tokens anti-CSRF ou sessões específicas, ajustes adicionais de cabeçalhos/cookies ou ferramentas complementares de teste web podem ser necessários.

4.3 Password Spraying e Enumeração em SMB
Em serviços SMB (portas 139/445), a enumeração prévia de contas válidas ajuda a direcionar o teste sem gerar ruído desnecessário. O password spraying aplica uma senha específica (ou lista muito curta) em uma lista de usuários:

Bash
# Exemplo de password spraying contra lista de usuários com senha única (-p)
medusa -h <IP_ALVO> -U wordlists/users.txt -p <SENHA_TESTE> -M smbnt -t 2
-U wordlists/users.txt: lista de nomes de usuários.

-p <SENHA_TESTE>: senha única aplicada em spray entre os usuários.

-M smbnt: módulo SMB para autenticação Windows/Samba.

5. Validação de Resultados e Evidências
Durante a execução do laboratório, a validação deve verificar:

Conectividade e serviço ativo: confirmação de que a porta e o protocolo respondem no ambiente Host-Only.

Identificação de credenciais válidas ou bloqueios: observação do retorno do Medusa para credenciais aceitas, rejeitadas ou eventuais limitações/bloqueios do serviço.

Evidências visuais (opcional): capturas de tela organizadas em ./images/ (ex.: ![FTP](./images/ftp.png)).

6. Recomendações de Mitigação e Defesa
Política de Senhas e MFA: exigir senhas longas e não reutilizadas, combinadas com Autenticação Multifator (MFA) sempre que possível.

Rate Limiting e Proteção contra Automação: aplicar limitação de taxa de requisições, bloqueio temporário progressivo ou desafios anti-automação (CAPTCHA / reCAPTCHA) em fluxos de login.

Hardening de Serviços: desabilitar protocolos legados ou desnecessários (como FTP em texto claro quando SFTP/FTPS for adequado) e manter sistemas e serviços atualizados.

Monitoramento e Resposta: centralizar logs de autenticação (tentativas falhas em série, spraying distribuído por IP/conta) e configurar alertas para comportamentos anômalos.

7. Estrutura do Repositório
Plaintext
.
├── README.md
├── wordlists/
│   ├── users.txt
│   └── passwords.txt
└── images/          # Capturas de tela opcionais da execução em laboratório

### Como salvar no GitHub agora:
1. No seu repositório, clique no ícone de **lápis** no canto superior direito da caixa do `README`.
2. Selecione tudo (`Ctrl + A`), apague e cole (`Ctrl + V`) o bloco acima.
3. Clique no botão verde **Commit changes...** (e confirme na janela que abrir).

Depois disso, é só copiar o link `[https://github.com/Viniciuszevedo/dio-bruteforce-medusa-kali](https://github.com/Viniciuszevedo/dio-bruteforce-medusa-kali)` e enviar na DIO.
