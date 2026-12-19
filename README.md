# brute-force-kali-medusa
Estudo documentado sobre ataques Brute Force, Kali Linux, Medusa e medidas de prevenção.

# Projeto: Brute Force com Kali Linux e Medusa

## 1. Introdução

Neste projeto, vou apresentar um estudo sobre ataques de força bruta, também conhecidos como Brute Force, utilizando como referência o Kali Linux e a ferramenta Medusa.

O objetivo é entender como esses ataques funcionam, como algumas ferramentas são utilizadas na área de segurança da informação e quais cuidados podemos tomar para evitar invasões.

Também vou abordar exemplos envolvendo FTP, SMB e páginas de login de sites.

## 2. Ferramentas estudadas

Durante o estudo, conheci algumas ferramentas utilizadas na área de cibersegurança:

- **Kali Linux:** sistema Linux que possui várias ferramentas para testes de segurança.
- **Medusa:** ferramenta utilizada para testar combinações de usuários e senhas.
- **VirtualBox:** programa que permite utilizar máquinas virtuais no computador.
- **Metasploitable 2:** sistema criado para estudos de segurança e testes de vulnerabilidades.
- **DVWA:** site de testes criado para aprender sobre falhas de segurança em aplicações web.
- **Nmap:** ferramenta utilizada para identificar portas abertas e serviços em uma rede.

## 3. O que é Brute Force?

Brute Force é um tipo de ataque que tenta descobrir uma senha testando várias combinações diferentes.

Por exemplo, uma pessoa que utiliza uma senha muito simples, como 123456, pode acabar facilitando o acesso de alguém que tente descobrir sua senha.

Esse tipo de ataque mostra a importância de utilizar senhas mais seguras e evitar combinações fáceis.

## 4. Teste em FTP

FTP é um serviço utilizado para transferir arquivos entre computadores.

Uma configuração insegura ou uma senha fraca pode permitir que pessoas não autorizadas consigam acessar arquivos de um servidor.

Um exemplo de comando para identificar o serviço FTP utilizando o Nmap seria:

```bash
nmap -sV -p 21 IP_DO_LABORATORIO
```

Também podemos estudar a utilização do Medusa para testar a segurança das senhas em um ambiente autorizado.

Exemplo de comando:

```bash
medusa -h IP_DO_LABORATORIO -u usuario_teste -P senhas.txt -M ftp
```

Esse comando representa um exemplo de auditoria de autenticação no serviço FTP.

## 5. Testes em páginas de login (DVWA)

O DVWA é uma aplicação criada para estudar falhas de segurança em sites.

Uma das situações que podemos analisar é o formulário de login.

Quando um site não possui proteção adequada, pode permitir várias tentativas de acesso utilizando senhas diferentes.

Alguns problemas comuns são:

- Não limitar tentativas de login.
- Permitir senhas muito simples.
- Não bloquear acessos suspeitos.
- Não utilizar autenticação em duas etapas.

Esse estudo ajuda a entender por que os sites precisam de mecanismos de proteção.

## 6. Password Spraying em SMB

O SMB é um serviço utilizado para compartilhar arquivos e recursos entre computadores.

O Password Spraying é uma técnica que tenta utilizar a mesma senha em diferentes contas.

Exemplo:

| Usuário | Senha de teste |
|---|---|
| usuario01 | SenhaTeste2026 |
| usuario02 | SenhaTeste2026 |
| usuario03 | SenhaTeste2026 |

O objetivo é demonstrar como várias contas podem ficar vulneráveis quando utilizam senhas iguais ou muito simples.

## 7. O que são Wordlists?

Wordlists são arquivos que possuem listas de palavras ou senhas utilizadas em testes de segurança.

Exemplo de uma lista simples:

```text
123456
admin123
senha123
teste123
password
```

Essas listas ajudam a demonstrar como senhas comuns podem ser descobertas por ferramentas automatizadas.

## 8. Como evitar esses ataques?

Existem algumas maneiras de melhorar a segurança de contas e sistemas:

- Criar senhas fortes.
- Não utilizar a mesma senha em vários sites.
- Ativar autenticação em duas etapas.
- Limitar a quantidade de tentativas de login.
- Bloquear temporariamente acessos suspeitos.
- Manter os sistemas atualizados.
- Monitorar tentativas de acesso.
- Utilizar firewall para proteger os serviços.

## 9. O que aprendi com esse projeto?

Com esse estudo, consegui entender melhor como funcionam os ataques de força bruta e como ferramentas como Kali Linux, Medusa e Nmap são utilizadas na área de segurança da informação.

Também aprendi a diferença entre Brute Force e Password Spraying e percebi como senhas fracas podem representar um grande risco.

Estou começando meus estudos na área de cibersegurança e esse projeto ajudou a conhecer algumas ferramentas e conceitos importantes para continuar aprendendo.

## 10. Conclusão

Concluo que a segurança de senhas é muito importante para proteger informações pessoais e empresariais.

Mesmo sendo um estudo inicial, consegui conhecer ferramentas utilizadas por profissionais da área e entender melhor como acontecem algumas tentativas de invasão.

Pretendo continuar estudando e aprendendo mais sobre segurança de redes, sistemas e proteção de dados.

**Observação:** Este projeto foi desenvolvido como estudo teórico e documentação técnica. Os exemplos apresentados não representam testes executados em máquinas reais.

## 11. Referências

- Kali Linux: https://www.kali.org/
- Medusa: https://www.kali.org/tools/medusa/
- DVWA: https://github.com/digininja/DVWA
- Nmap: https://nmap.org/book/
- GitHub: https://github.com/
