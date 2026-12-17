# 🛡️ Simulação_Keylogger_com_Python

> Projeto educacional da DIO desenvolvido em Python e Windows 11, simulando o funcionamento de Keylogger e Ransomware em ambiente controlado. Inclui captura de teclas, envio de registros por e-mail, criptografia e descriptografia de arquivos, com foco no aprendizado sobre ameaças digitais e segurança da informação.

![Python](https://img.shields.io/badge/Linguagem-Python-blue)
![Windows](https://img.shields.io/badge/SO-Windows%2011-blue)
![VS Code](https://img.shields.io/badge/Editor-VS%20Code-007ACC)
![Status](https://img.shields.io/badge/Status-Concluído%20em%20laboratório-success)

---

## 📑 Sumário

- [1. Sobre o projeto](#-1-sobre-o-projeto)
- [2. Objetivos](#-2-objetivos)
- [3. Ambiente de desenvolvimento](#-3-ambiente-de-desenvolvimento)
- [4. Ferramentas e arquivos utilizados](#-4-ferramentas-e-arquivos-utilizados)
- [5. Projeto 1 — Keylogger](#-5-projeto-1--keylogger)
  - [Etapa 1 — Captura das teclas](#etapa-1--captura-das-teclas)
  - [Etapa 2 — Registro em arquivo](#etapa-2--registro-em-arquivo)
  - [Etapa 3 — Envio dos registros por e-mail](#etapa-3--envio-dos-registros-por-e-mail)
  - [Etapa 4 — Validação](#etapa-4--validação)
- [6. Projeto 2 — Ransomware simulado](#-6-projeto-2--ransomware-simulado)
  - [Etapa 1 — Preparação dos arquivos de teste](#etapa-1--preparação-dos-arquivos-de-teste)
  - [Etapa 2 — Criptografia dos arquivos](#etapa-2--criptografia-dos-arquivos)
  - [Etapa 3 — Geração da chave e mensagem](#etapa-3--geração-da-chave-e-mensagem)
  - [Etapa 4 — Descriptografia dos arquivos](#etapa-4--descriptografia-dos-arquivos)
  - [Etapa 5 — Validação do Ransomware](#etapa-5--validação-do-ransomware)
- [7. Resumo dos resultados](#-7-resumo-dos-resultados)
- [8. Recomendações de segurança](#-8-recomendações-de-segurança)
- [9. Estrutura do repositório](#-9-estrutura-do-repositório)
- [10. Conclusão](#-10-conclusão)
- [Referências](#-referências)

---

## 📌 1. Sobre o projeto

Este projeto apresenta a implementação de dois experimentos educacionais utilizando Python para simular comportamentos associados a malwares: Keylogger e Ransomware.

As atividades foram desenvolvidas no Windows 11, utilizando o Visual Studio Code, como parte do desafio prático da DIO.

O projeto foi dividido em dois cenários:

**Keylogger:**
- Captura de teclas digitadas;
- Armazenamento automático dos registros em arquivo de texto;
- Desenvolvimento de um segundo script para envio dos registros por e-mail;
- Validação utilizando frases fictícias.

**Ransomware simulado:**
- Criação de arquivos fictícios para teste;
- Desenvolvimento de script para criptografia;
- Geração automática de chave de descriptografia;
- Criação de mensagem simulada de resgate;
- Desenvolvimento de script separado para recuperar os arquivos.

O objetivo é compreender como essas ameaças podem comprometer informações e, principalmente, estudar medidas de prevenção, detecção e proteção.

> ⚠️ **Aviso de segurança:** todos os experimentos foram realizados em ambiente controlado e com finalidade exclusivamente educacional. Os scripts não devem ser utilizados contra pessoas, computadores ou arquivos de terceiros. Não execute os experimentos em ambientes de produção.

---

## 🎯 2. Objetivos

- Compreender o funcionamento de Keyloggers e Ransomwares;
- Desenvolver scripts em Python para simular comportamentos associados a essas ameaças;
- Identificar como informações podem ser capturadas e transmitidas;
- Compreender o processo de criptografia e descriptografia de arquivos;
- Identificar riscos relacionados à confidencialidade e disponibilidade dos dados;
- Conhecer medidas de prevenção e mitigação;
- Documentar os experimentos e utilizar o GitHub como portfólio técnico.

---

## 💻 3. Ambiente de desenvolvimento

| Item | Configuração |
|---|---|
| Sistema operacional | Windows 11 |
| Linguagem | Python |
| Editor | Visual Studio Code |
| Ambiente | Computador próprio / laboratório controlado |
| Projetos | Keylogger e Ransomware |

---

## 🧰 4. Ferramentas e arquivos utilizados

| Arquivo | Finalidade |
|---|---|
| `keylogger.pyw` | Script de captura das teclas digitadas |
| `log.txt` | Armazenamento local dos registros |
| `keylogger_email.txt` | Script desenvolvido para envio dos registros por e-mail |
| `Capturado.txt` | Arquivo com frases fictícias utilizadas nos testes |
| `ransomware.py` | Script responsável pela criptografia dos arquivos |
| `chave.key` | Chave gerada para permitir a descriptografia |
| `Leia isso.txt` | Mensagem de instruções simulada |
| `descriptografar.py` | Utiliza a chave para recuperar os arquivos |
| `test_files/` | Pasta contendo os arquivos-alvo utilizados no experimento |

---

## ⌨️ 5. Projeto 1 — Keylogger

### Etapa 1 — Captura das teclas

**Arquivo:** `keylogger.pyw`

**Objetivo:** desenvolver um script capaz de registrar as teclas digitadas durante um experimento controlado.

Foi desenvolvido o arquivo `keylogger.pyw`, responsável pela captura das teclas digitadas no ambiente Windows 11.

O script foi configurado para registrar as informações capturadas em um arquivo de texto criado automaticamente.

A extensão `.pyw` permite executar scripts Python no Windows sem a abertura automática de uma janela de console.

### Etapa 2 — Registro em arquivo

**Arquivo gerado:** `log.txt`

Durante a execução do Keylogger, as teclas capturadas foram armazenadas automaticamente no arquivo `log.txt`.

Para testar o funcionamento, foi criado o arquivo `Capturado.txt`, contendo frases fictícias que foram digitadas durante o experimento.

| Arquivo | Descrição |
|---|---|
| `Capturado.txt` | Frases utilizadas nos testes |
| `log.txt` | Registros das teclas capturadas |

Essa etapa permitiu observar como informações digitadas podem ser armazenadas localmente por um programa.

### Etapa 3 — Envio dos registros por e-mail

**Arquivo:** `keylogger_email.txt`

Posteriormente, foi desenvolvido um segundo script, responsável pelo envio dos registros capturados para uma conta de e-mail escolhida para o experimento.

O objetivo foi demonstrar como informações armazenadas localmente podem ser encaminhadas para outro destino.

O recebimento dos e-mails foi validado e documentado por meio de capturas de tela.

**Evidências:** adicionar imagens dos e-mails recebidos na pasta `Images`.

### Etapa 4 — Validação

O experimento foi realizado utilizando frases fictícias.

**Fluxo do teste:**

1. Preparação das frases no arquivo `Capturado.txt`;
2. Digitação das frases no ambiente Windows 11;
3. Captura das teclas pelo `keylogger.pyw`;
4. Registro automático no arquivo `log.txt`;
5. Utilização do `keylogger_email.txt` para envio dos registros;
6. Verificação dos e-mails recebidos;
7. Registro das evidências por capturas de tela.

---

## 🔐 6. Projeto 2 — Ransomware simulado

### Etapa 1 — Preparação dos arquivos de teste

**Pasta:** `test_files/`

**Objetivo:** preparar arquivos fictícios para simular um cenário de criptografia.

Foi criada uma pasta chamada `test_files`, contendo dois arquivos utilizados como alvos do experimento:

| Arquivo | Finalidade |
|---|---|
| `dados_confidencias.txt` | Arquivo fictício utilizado no teste |
| `senhas.txt` | Arquivo fictício utilizado no teste |

Esses arquivos foram preparados exclusivamente para o laboratório, permitindo observar os efeitos da criptografia sem comprometer documentos pessoais.

### Etapa 2 — Criptografia dos arquivos

**Arquivo:** `ransomware.py`

**Objetivo:** simular o comportamento de um ransomware por meio da criptografia dos arquivos de teste.

Foi desenvolvido o script `ransomware.py`, responsável por executar o processo de criptografia dos arquivos selecionados na pasta `test_files`.

Após a execução, os arquivos passaram a exigir o processo de descriptografia para que seu conteúdo original pudesse ser recuperado.

### Etapa 3 — Geração da chave e mensagem

Durante a execução do script, foram criados automaticamente dois arquivos:

| Arquivo | Finalidade |
|---|---|
| `chave.key` | Armazena a chave necessária para realizar a descriptografia |
| `Leia isso.txt` | Apresenta uma mensagem simulada informando que os arquivos haviam sido comprometidos e fornecendo instruções |

A chave gerada foi utilizada posteriormente no processo de recuperação dos arquivos.

Essa etapa demonstra a importância da proteção das chaves criptográficas e dos mecanismos de recuperação de dados.

### Etapa 4 — Descriptografia dos arquivos

**Arquivo:** Script de descriptografia desenvolvido separadamente.

Após o desenvolvimento do ransomware, foi criado outro script com a finalidade de reverter a criptografia aplicada aos arquivos.

O processo utilizou a chave armazenada em `chave.key` para recuperar o conteúdo original dos arquivos de teste.

Essa etapa demonstrou como a descriptografia pode restaurar os dados quando a chave correta está disponível.

### Etapa 5 — Validação do Ransomware

O teste foi realizado utilizando os dois arquivos fictícios da pasta `test_files`.

**Fluxo do experimento:**

1. Criação dos arquivos fictícios;
2. Execução do `ransomware.py`;
3. Criptografia dos arquivos selecionados;
4. Geração automática de `chave.key`;
5. Criação do arquivo `Leia isso.txt`;
6. Execução do script de descriptografia;
7. Utilização da chave para reverter a criptografia;
8. Verificação da recuperação dos arquivos.

**Evidências:** adicionar capturas de tela da criptografia, dos arquivos gerados e da recuperação dos arquivos.

---

## 📊 7. Resumo dos resultados

| Projeto | Atividade | Resultado |
|---|---|---|
| Keylogger | Captura de teclas | Script desenvolvido |
| Keylogger | Registro local | `log.txt` criado automaticamente |
| Keylogger | Envio por e-mail | Recebimento validado por capturas |
| Ransomware | Criptografia | Script desenvolvido e executado |
| Ransomware | Geração da chave | `chave.key` criado automaticamente |
| Ransomware | Mensagem simulada | `Leia isso.txt` criado |
| Ransomware | Descriptografia | Script separado desenvolvido |
| Ransomware | Recuperação | Arquivos de teste recuperados |

Os experimentos permitiram observar dois impactos distintos associados a malwares:

- **Keylogger:** comprometimento da confidencialidade das informações por meio da captura e transmissão de dados digitados.
- **Ransomware:** comprometimento da disponibilidade dos arquivos por meio da criptografia.

Os resultados apresentados correspondem exclusivamente ao ambiente de laboratório utilizado.

---

## 🛡️ 8. Recomendações de segurança

Com base nos experimentos realizados, algumas medidas são importantes para reduzir os riscos relacionados a essas ameaças:

1. **Antivírus:** manter ferramentas de proteção atualizadas e habilitadas.
2. **Firewall:** controlar conexões de entrada e saída.
3. **Backups:** manter cópias de segurança periódicas e protegidas contra alterações indevidas.
4. **Sandboxing:** analisar arquivos suspeitos em ambientes isolados.
5. **Atualizações:** manter sistemas operacionais e aplicações atualizados.
6. **Menor privilégio:** evitar utilizar contas administrativas nas atividades cotidianas.
7. **Autenticação multifator:** habilitar MFA nas contas sempre que disponível.
8. **Monitoramento:** observar processos, arquivos e comportamentos incomuns.
9. **Conscientização:** evitar abrir anexos e executar arquivos de origem desconhecida.
10. **Proteção de credenciais:** nunca armazenar senhas ou tokens diretamente em scripts ou repositórios públicos.

### ⚠️ Cuidados específicos

- Não publique credenciais de e-mail ou senhas de aplicativo.
- Não compartilhe chaves criptográficas que possam expor dados.
- Não utilize arquivos pessoais nos testes de ransomware.
- Mantenha cópias de segurança antes de qualquer experimento de criptografia.
- Utilize exclusivamente arquivos fictícios e ambientes controlados.

---

## 📁 9. Estrutura do repositório

```text
python-keylogger-ransomware-lab/
│
├── README.md
│
├── Images/
│   │
│   ├── keylogger/
│   │   ├── Arquivo de log criado.png
│   │   ├── Arquivo usado para teste de escrita.png
│   │   ├── Conteudo do email.png
│   │   └── Email recebido.png
│   │
│   └── Malware/
│       ├── Dados criptografados(1).png
│       ├── Dados criptografados.png
│       ├── Dados descriptografados(1).png
│       ├── Dados descriptografados(2).png
│       ├── Dados_confidenciais.png
│       ├── Leia isso!.png
│       └── Senhas.png
│
└── Scripts/
    │
    ├── keylogger/
    │   ├── Capturado.txt
    │   ├── keylogger.pyw
    │   ├── keylogger_email.py
    │   └── log.txt
    │
    └── Malware/
        ├── chave.key
        ├── descriptografar.py
        ├── LEIA ISSO.TXT
        ├── ransomware.py
        ├── dados_confidenciais.txt
        └── senhas.txt
```

---

## 🏁 10. Conclusão

O desenvolvimento deste projeto permitiu compreender, de forma prática, dois comportamentos associados a ameaças digitais: a captura e transmissão de informações por meio de um Keylogger e a criptografia de arquivos por meio de um Ransomware simulado.

No primeiro experimento, foram desenvolvidos scripts para capturar teclas, armazenar registros localmente e encaminhar os dados por e-mail.

No segundo, foi desenvolvido um mecanismo de criptografia de arquivos fictícios, geração automática de chave e recuperação dos dados por meio de um script de descriptografia.

Além do aprendizado técnico em Python, os experimentos reforçaram a importância de medidas preventivas, como backups, controle de acesso, proteção de credenciais, monitoramento e conscientização dos usuários.

A atividade contribuiu para consolidar conhecimentos de programação e fundamentos de cibersegurança, além de exercitar a documentação técnica e a utilização do GitHub como portfólio de aprendizagem.

---

## 📚 Referências

- DIO — Desafio de simulação de malwares com Python
- Python — Documentação oficial
- Cryptography — Documentação oficial
- pynput — Biblioteca Python
- smtplib — Documentação oficial
- GitHub — Guia de Markdown
- GitHub — Quick Start
