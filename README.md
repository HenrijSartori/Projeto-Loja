[Tests PlayWright] (https://github.com/HenrijSartori/Projeto-com-uso-do-PlayWright/blob/main/.github/workflows/playwright.yml)

# Projeto Loja

Suíte de testes automatizados de ponta a ponta para uma loja web. O projeto valida fluxos de autenticação, apresentação dos produtos, ordenação do catálogo e disponibilidade de compra usando Playwright e JavaScript.

## Visão geral

A aplicação testada é uma loja fictícia hospedada em:

`https://tsvini.github.io/custo-oculto-fabrica/loja/`

Os testes acessam a interface como um usuário real, interagem com os elementos da página e verificam o resultado esperado. A base URL pode ser substituída por meio da variável `baseURL`.

## Cobertura dos testes

### Login

- Login com usuário e senha válidos.
- Usuário ou senha incorretos.
- Usuário bloqueado.
- Usuário vazio.
- Senha vazia.
- Validação de redirecionamento para a página de produtos.
- Validação do título da página após o login.

### Produtos

- Ordenação por nome, de A a Z.
- Ordenação por nome, de Z a A.
- Ordenação por preço, do menor para o maior.
- Ordenação por preço, do maior para o menor.
- Verificação de que um produto esgotado permanece visível.
- Verificação de que o botão de compra de um produto esgotado fica desabilitado.

As opções de ordenação e os respectivos campos de comparação ficam em `dados/ordenacao.json`. Os casos de erro de login ficam em `dados/login.json`, permitindo ampliar a cobertura sem alterar os testes.

## Tecnologias

- [Playwright](https://playwright.dev/) e `@playwright/test`
- JavaScript
- Page Object Model
- Fixtures customizadas
- Dados de teste em JSON
- Variáveis de ambiente com `dotenv`
- GitHub Actions
- Relatório HTML do Playwright

## Estrutura do projeto

```text
.
├── .github/workflows/
│   └── playwright.yml       # Execução automática no GitHub Actions
├── dados/
│   ├── login.json           # Casos de validação de login
│   └── ordenacao.json       # Opções e regras de ordenação
├── e2e/
│   └── example.spec.js      # Exemplo gerado pelo Playwright
├── fixtures/
│   └── paginas.js           # Fixtures das páginas
├── pages/
│   ├── LoginPage.js         # Page Object da autenticação
│   └── ProdutosPage.js      # Page Object do catálogo
├── tests/
│   ├── login.spec.js        # Cenários de login
│   └── produtos.spec.js     # Cenários do catálogo
├── .env.example             # Modelo das variáveis de ambiente
├── playwright.config.js     # Configuração global do Playwright
└── package.json             # Dependências e scripts npm
```

## Pré-requisitos

- Node.js LTS
- npm
- Conexão com a internet para instalar dependências e acessar a aplicação

## Instalação

1. Clone o repositório e acesse a pasta do projeto:

```bash
git clone <URL_DO_REPOSITORIO>
cd projeto-loja
```

2. Instale as dependências:

```bash
npm install
```

3. Instale os navegadores usados pelo Playwright:

```bash
npx playwright install
```

Em ambientes Linux sem as bibliotecas de sistema necessárias, use:

```bash
npx playwright install --with-deps
```

## Configuração

Copie o arquivo `.env.example` para `.env`:

```bash
cp .env.example .env
```

No Windows, o arquivo pode ser criado manualmente a partir do modelo. O `.env` deve conter:

```dotenv
LOJA_USUARIO=cliente
LOJA_SENHA=leigo123
```

As variáveis disponíveis são:

- `LOJA_USUARIO`: usuário usado nos testes de login e acesso ao catálogo.
- `LOJA_SENHA`: senha correspondente ao usuário.
- `LOJA_VERSAO`: versão opcional da aplicação a ser testada. Quando definida, o teste adiciona `?versao=<valor>` à URL de login.
- `baseURL`: URL opcional da aplicação. Se não for informada, o projeto usa a URL pública definida em `playwright.config.js`.
- `CI`: ativa comportamentos específicos de integração contínua, como retries e execução serial.

Não versione o arquivo `.env`; ele é ignorado pelo Git.

## Executando os testes

Execute toda a suíte:

```bash
npm test
```

Ou diretamente:

```bash
npx playwright test
```

Execute apenas os testes marcados como smoke:

```bash
npm run smoke
```

Execute em um navegador específico:

```bash
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit
```

Execute um arquivo específico:

```bash
npx playwright test tests/login.spec.js
npx playwright test tests/produtos.spec.js
```

Execute em modo interativo:

```bash
npx playwright test --ui
```

## Projetos e configuração

O arquivo `playwright.config.js` define:

- Diretório de testes: `./tests`
- Execução paralela por padrão
- Projetos para Chromium, Firefox e WebKit
- Atributo de localização usado nos testes: `data-test`
- Relatório HTML
- Captura de screenshot somente em falhas
- Captura de trace na primeira tentativa após uma falha
- Dois retries no ambiente de CI
- Execução com um worker no ambiente de CI
- Bloqueio do uso de `test.only` no CI

Os testes principais ficam em `tests/`. O diretório `e2e/` contém um exemplo gerado pelo Playwright e não faz parte da cobertura principal da loja.

## Page Objects e fixtures

Os Page Objects concentram os seletores e as ações da interface:

- `LoginPage` abre a página de autenticação, informa usuário e senha e dispara o login.
- `ProdutosPage` seleciona a ordenação, lê nomes e preços, e localiza produtos pelo texto.

A fixture `fixtures/paginas.js` disponibiliza `loginPage` e `produtosPage` para os testes, evitando inicialização repetida e mantendo os cenários mais legíveis.

## Dados de teste

Os arquivos JSON permitem alterar cenários sem modificar o código dos testes:

- `dados/login.json` contém usuário, senha, cenário e mensagem de erro esperada.
- `dados/ordenacao.json` contém a opção de ordenação, o campo comparado e o sentido esperado.

Os preços são convertidos do formato brasileiro (`R$ 1.234,56`) para números antes da comparação.

## Relatórios e evidências

Após a execução, o Playwright gera um relatório HTML:

```bash
npx playwright show-report
```

Em caso de falha, o projeto também pode gerar:

- Screenshot da página no momento da falha
- Trace para depuração da primeira nova tentativa

Os diretórios gerados, como `test-results/` e `playwright-report/`, não devem ser versionados.

## Integração contínua

O workflow `.github/workflows/playwright.yml` é executado em pushes e pull requests para as branches `main` ou `master`.

No GitHub Actions, o workflow:

1. Faz o checkout do repositório.
2. Configura uma versão LTS do Node.js.
3. Instala dependências com `npm ci`.
4. Instala os navegadores e dependências do sistema.
5. Executa toda a suíte.
6. Publica o relatório HTML como artifact por 30 dias.

Para executar os testes no workflow, configure os seguintes secrets no repositório:

- `LOJA_USUARIO`
- `LOJA_SENHA`

## Boas práticas para novos testes

- Use os Page Objects para ações e seletores da interface.
- Mantenha os testes focados em comportamento observável.
- Use dados JSON quando houver múltiplos casos semelhantes.
- Prefira `data-test` como atributo de localização.
- Marque cenários rápidos e essenciais com `@smoke`.
- Evite dependências entre testes e mantenha o estado preparado no `beforeEach`.
- Registre novos cenários em `dados/` quando forem apenas variações de uma regra existente.
