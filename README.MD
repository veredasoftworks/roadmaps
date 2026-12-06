# Roadmaps

Repositório estruturado como uma API estática de leitura (`GET`) baseada em arquivos `.json` acessíveis diretamente via URL `raw` do GitHub.

O objetivo central é centralizar notas, atualizações e textos de evolução de diferentes aplicações web em uma estrutura leve, versionada e de fácil consumo, voltada para uso próprio.

## Visão Geral e Funcionamento

* **Tecnologia primária:** arquivos `.json`.
* **Consumo:** requisições `GET` diretas aos arquivos `raw` hospedados no repositório.
* **Execução local:** não é necessário rodar o projeto localmente; o fluxo consiste em editar e versionar os arquivos `.json`.
* **Público-alvo:** uso próprio (autoria e consumo pessoal).

## Organização por Pastas e Estrutura de Dados

Cada pasta na raiz do repositório representa um projeto ou aplicação web específica. Dentro da estrutura de cada projeto, os registros são organizados por ano e mês:

* **12 arrays por ano:** cada mês do ano possui seu próprio array (`[]`).
* **Objetos por dia com registro:** dentro do array de um mês, cada item (`{}`) corresponde a um dia em que houve algo para publicar ou registrar — dias sem novidades não precisam de entrada.
* **Novos textos:** conforme novos conteúdos são redigidos, basta adicionar um novo objeto dentro do array correspondente ao mês.

### Exemplo de Estrutura de Pastas

```text
roadmaps/
├── README.md
└── nome-da-aplicacao/
    └── 2026/
        ├── 01.json
        ├── 02.json
        └── ...