# DevProduction

Sistema acadêmico de apoio ao **controle de produção industrial**, desenvolvido para organizar ordens de produção, operadores, máquinas, produtos e itens produzidos.

[![Publicar no GitHub Pages](https://github.com/estudantekeynan-lgtm/Projeto-Producao/actions/workflows/pages.yml/badge.svg)](https://github.com/estudantekeynan-lgtm/Projeto-Producao/actions/workflows/pages.yml)

> **Projeto acadêmico — Grupo C | Banco de Dados 360°**

## Demonstração

Acesse a aplicação publicada:

**[Abrir o DevProduction no GitHub Pages](https://estudantekeynan-lgtm.github.io/Projeto-Producao/)**

## Sobre o projeto

O projeto apresenta uma proposta de solução para apoiar o planejamento e o acompanhamento de processos produtivos. A aplicação destaca recursos relacionados a ordens de produção, produtos compostos, controle de qualidade, simulação de produção e Bloco K do SPED Fiscal.

Além da interface web, o repositório contém a modelagem e a implementação do banco de dados do cenário **Controle de Produção**. O modelo foi construído para substituir uma estrutura inicial com dados repetidos, como `produto1`, `produto2`, `quantidade_produto1` e `quantidade_produto2`, por uma estrutura relacional mais organizada e flexível.

## Objetivos

- Organizar o cadastro de operadores, máquinas e produtos.
- Controlar ordens de produção e seus respectivos itens.
- Registrar a quantidade produzida por produto e por ordem.
- Aplicar chaves primárias, chaves estrangeiras e restrições de integridade.
- Demonstrar conceitos de DDL, DML, DQL e TCL.
- Aplicar normalização até a Terceira Forma Normal.
- Utilizar índices e `EXPLAIN` para analisar consultas.
- Apresentar uma interface clara para a proposta do sistema.

## Funcionalidades apresentadas

- **Ordens de produção:** acompanhamento das etapas e organização das ordens.
- **Produtos compostos:** controle de produtos, matérias-primas e subprodutos.
- **Controle de qualidade:** apoio à avaliação dos itens produzidos.
- **Simulador de produção:** acompanhamento de previsão, insumos e recursos.
- **Bloco K — SPED Fiscal:** apresentação da importância do controle de estoque e produção para a organização fiscal.

## Modelo do banco de dados

O banco foi dividido nas seguintes tabelas:

- `operadores`: armazena nome, telefone e turno dos operadores.
- `maquina`: registra modelo e status das máquinas.
- `produto`: armazena descrição e preço dos produtos.
- `ordem_producao`: registra prioridade, datas, operador responsável e máquina utilizada.
- `item_producao`: relaciona uma ordem a um produto e registra quantidade, turno e status da produção.

### Relacionamentos principais

- Um operador pode estar relacionado a várias ordens de produção.
- Uma máquina pode realizar várias ordens de produção.
- Uma ordem de produção possui um ou mais itens de produção.
- Um produto pode aparecer em vários itens de produção.

A tabela `item_producao` evita a utilização de colunas repetitivas e permite registrar qualquer quantidade de produtos em uma ordem.

## Tecnologias utilizadas

- HTML5
- CSS3
- MySQL
- Git e GitHub
- GitHub Actions
- GitHub Pages
- brModelo para modelagem do banco de dados

## Estrutura do repositório

```text
Projeto-Producao/
├── APP/
│   ├── css/
│   │   └── style.css
│   ├── img/
│   │   └── imagens e ilustrações do site
│   └── index.html
├── DER-Dados/
│   ├── ESQUEMA FISICO PROJETO.sql
│   ├── ESQUEMA LOGICO PROJETOS.brM
│   ├── dicionario_dados_producao.pdf
│   └── projeto conceitual.brM
├── CENARIOS_BANCO_DE_DADOS_360_MODELO_ENTREGA_PREENCHIVEL.docx
├── controle_producao.sql
├── README.md
└── .github/
    └── workflows/
        └── pages.yml
```

## Como executar o site localmente

Não é necessário instalar dependências para visualizar a interface. Basta clonar o repositório e abrir o arquivo `APP/index.html` no navegador:

```bash
git clone https://github.com/estudantekeynan-lgtm/Projeto-Producao.git
cd Projeto-Producao
```

Depois, abra `APP/index.html` no navegador.

Para executar com um servidor local simples usando Python:

```bash
python3 -m http.server 8000 --directory APP
```

Acesse:

```text
http://localhost:8000
```

## Como executar o banco de dados

O script principal está no arquivo `controle_producao.sql`. Ele cria o banco `Projeto_Producao`, as tabelas, as constraints e os dados iniciais.

No MySQL, execute:

```bash
mysql -u seu_usuario -p < controle_producao.sql
```

Ou abra o arquivo em uma ferramenta como MySQL Workbench e execute o script completo.

O script deve ser executado em um ambiente MySQL compatível com `AUTO_INCREMENT`, `ENUM`, `CHECK`, chaves estrangeiras e comandos de criação de banco.

## Integridade e normalização

O projeto utiliza:

- `PRIMARY KEY` para identificar cada registro.
- `FOREIGN KEY` para garantir os relacionamentos entre tabelas.
- `NOT NULL` para exigir campos obrigatórios.
- `AUTO_INCREMENT` para gerar identificadores automaticamente.
- `CHECK` para validar quantidade, turno, preço e status.
- `DEFAULT` para definir valores padrão.

A estrutura também aplica normalização. Os grupos repetitivos da tabela original foram removidos, os dados foram separados por entidade e as dependências transitivas foram eliminadas. Dessa forma, o banco reduz duplicidade e facilita atualizações.

## Consultas e desempenho

O projeto contempla consultas com:

- `JOIN` para relacionar ordens, operadores, máquinas e produtos.
- `SUM` e `GROUP BY` para calcular totais produzidos.
- `COUNT` para analisar a quantidade de ordens.
- `COMMIT` e `ROLLBACK` para demonstrar transações.
- Índices para campos utilizados em filtros e relacionamentos.
- `EXPLAIN` para analisar o plano de execução das consultas.

## Publicação contínua

O arquivo `.github/workflows/pages.yml` copia o conteúdo de `APP` para o artefato do GitHub Pages. A cada alteração enviada para a branch `main`, o GitHub Actions executa o workflow e atualiza o site publicado.

## Equipe

- Keynan Fellipe dos Santos
- Arthur de Medeiros Nunes
- Dandara Pessôa Dias
- Felipe Rodrigues

## Status

Projeto acadêmico em desenvolvimento e apresentação. A interface está publicada no GitHub Pages e o material de modelagem e banco de dados está disponível no repositório.

## Licença

Este projeto foi desenvolvido para fins acadêmicos e educacionais. Consulte os responsáveis antes de reutilizar os materiais em outros contextos.
