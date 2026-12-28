# Auditoria de Permissões no Linux

## Sobre o projeto

Este projeto consiste em um laboratório prático desenvolvido para estudar e demonstrar o funcionamento das permissões de arquivos no Linux, com foco em Segurança da Informação.

O objetivo é compreender como as permissões controlam o acesso aos arquivos e como configurações inadequadas podem comprometer a segurança de um sistema.

## Objetivos

- Compreender as permissões de leitura, escrita e execução.
- Identificar as permissões do proprietário, grupo e outros usuários.
- Aplicar permissões utilizando o comando `chmod` em formato numérico.
- Analisar os riscos de permissões excessivamente abertas.
- Aplicar configurações adequadas para diferentes níveis de acesso.

## Estrutura do projeto

```text
AuditoriaPermissoesLinux/
├── README.md
├── arquivos_teste/
│   ├── publico.txt
│   ├── interno.txt
│   ├── confidencial.txt
│   └── script_teste.sh
└── documentacao/
    └── analise_permissoes.md
```

## Permissões utilizadas

| Arquivo          | Permissão | Descrição                                                       |
| ---------------- | --------- | --------------------------------------------------------------- |
| publico.txt      | 644       | Proprietário pode ler e modificar; demais podem ler.            |
| interno.txt      | 640       | Proprietário pode ler e modificar; grupo pode ler.              |
| confidencial.txt | 600       | Somente o proprietário pode ler e modificar.                    |
| script_teste.sh  | 750       | Proprietário possui acesso completo; grupo pode ler e executar. |

## Tecnologias utilizadas

- Linux (Ubuntu via WSL)
- Terminal Bash
- Comando chmod
- Git e GitHub

## Conhecimentos desenvolvidos

Durante o desenvolvimento, foram praticados conceitos de permissões de arquivos, controle de acesso, proteção de informações e aplicação de configurações mais restritivas.

## Segurança da Informação

O projeto demonstra a importância de aplicar o princípio do menor privilégio, concedendo aos usuários somente as permissões necessárias para realizar suas atividades.

## Utilização de Inteligência Artificial

A Inteligência Artificial foi utilizada como ferramenta de apoio ao aprendizado, auxiliando na compreensão dos comandos, organização das atividades e documentação do projeto. A execução dos comandos e a aplicação prática foram realizadas pelo autor.

## Autor

Leonardo

Projeto desenvolvido para fins educacionais e de aprendizado em Segurança da Informação.
