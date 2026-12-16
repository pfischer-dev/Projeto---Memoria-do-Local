# Memória do Lugar

### História que Conecta

Uma aplicação web que busca reunir informações históricas, geográficas e demográficas sobre localidades, permitindo explorar um pouco mais sobre os lugares por meio de consultas por CEP ou texto.

O **Memória do Lugar** é um projeto desenvolvido com Node.js e Express, que integra diferentes fontes de dados para apresentar informações sobre municípios e localidades brasileiras.

O projeto está em desenvolvimento e faz parte da minha jornada de aprendizado em desenvolvimento web, com foco na integração de APIs, organização de código e tratamento de dados de diferentes fontes.

---

## Objetivo do projeto

A proposta do Memória do Lugar é aproximar as pessoas da história e das características dos lugares onde vivem, trabalham ou por onde passam.

A partir de uma consulta, a aplicação busca identificar a localidade informada e reunir dados que ajudem a compreender melhor seu contexto histórico, geográfico e demográfico.

A ideia é construir uma ferramenta que vá além da simples consulta de endereço, valorizando a memória e a identidade dos lugares.

## Funcionalidades

### Implementações atuais

- Consulta de localidades por CEP.
- Consulta por nome de cidade, rua ou outra referência textual.
- Identificação e tratamento dos diferentes tipos de entrada.
- Consulta de informações de endereço por meio da API ViaCEP.
- Integração com dados do IBGE e SIDRA para obtenção de informações municipais e estatísticas.
- Consulta geográfica utilizando o Nominatim, serviço de geocodificação do OpenStreetMap.
- Consulta complementar à Wikipédia para obtenção de referências históricas.
- Organização dos dados retornados por diferentes serviços em uma estrutura comum.
- Apresentação das informações em páginas renderizadas com EJS.

### Em desenvolvimento

- Aprimoramento da identificação de localidades e da precisão das consultas.
- Ampliação das fontes históricas e documentais.
- Melhorias na apresentação e organização das informações.
- Evolução da experiência de pesquisa para oferecer resultados mais contextualizados.

## Tecnologias utilizadas

| Tecnologia | Aplicação no projeto |
|---|---|
| Node.js | Ambiente de execução JavaScript no servidor |
| Express | Estruturação do servidor e gerenciamento de rotas |
| EJS | Renderização dinâmica das páginas |
| JavaScript | Lógica da aplicação e integração entre serviços |
| Axios | Comunicação com APIs externas |
| HTML5 | Estruturação das páginas |
| CSS3 | Estilização da interface |


**Observação:** o PostgreSQL faz parte dos meus estudos e da evolução técnica, mas não deve ser entendido como banco de dados já integrado à versão atual da aplicação.

## Fontes de dados e serviços externos

O projeto utiliza diferentes serviços para obter informações complementares sobre as localidades pesquisadas.

### IBGE e SIDRA

Utilizados para consultar informações oficiais e estatísticas dos municípios brasileiros, como dados populacionais, territoriais e indicadores socioeconômicos, conforme a disponibilidade de cada tabela e variável.

- [IBGE](https://www.ibge.gov.br/)
- [SIDRA – Sistema IBGE de Recuperação Automática](https://sidra.ibge.gov.br/)

### ViaCEP

Utilizado para identificar informações de endereço a partir de um CEP informado pelo usuário.

- [ViaCEP](https://viacep.com.br/)

### Nominatim / OpenStreetMap

Utilizado para geocodificação e identificação de referências geográficas a partir de endereços e nomes de localidades.

- [Nominatim](https://nominatim.org/)
- [OpenStreetMap](https://www.openstreetmap.org/)

### Wikipédia

Utilizada como fonte complementar de referências históricas e informações gerais sobre localidades.

As informações obtidas por essa fonte devem ser tratadas como referências para consulta e contextualização, não como substitutas de documentação histórica ou fontes oficiais.

A proposta é ampliar gradualmente a utilização de fontes documentais e institucionais, buscando maior confiabilidade e rastreabilidade das informações apresentadas.

## Organização do projeto

A aplicação foi organizada em módulos, separando as responsabilidades de rotas, serviços externos, funções auxiliares e apresentação das informações.

```text
Projeto---Memoria-do-Local/
│
├── public/
│   ├── css/
│   ├── images/
│   └── js/
│
├── services/
│   ├── consultarCaseCepService.js
│   ├── consultarCaseTextoService.js
│   ├── ibgeService.js
│   ├── nominatimService.js
│   ├── viaCepService.js
│   └── wikipediaService.js
│
├── utils/
│   ├── criarConsultaGeografica.js
│   ├── identificarPesquisa.js
│   └── montarLocalHistorico.js
│
├── views/
│   ├── components/
│   ├── partials/
│   └── index.ejs
│
├── .gitignore
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

A estrutura pode sofrer alterações durante o desenvolvimento, conforme novas funcionalidades forem implementadas.

## Fluxo geral da aplicação

De maneira simplificada, o funcionamento segue estas etapas:

1. **Entrada da consulta:** o usuário informa um CEP, nome de cidade, rua ou outra referência textual.
2. **Identificação da pesquisa:** a aplicação analisa a entrada para identificar o tipo de consulta.
3. **Consulta aos serviços:** conforme o tipo de entrada, são acionados os serviços responsáveis por buscar os dados nas APIs externas.
4. **Tratamento das informações:** os dados retornados são organizados e preparados para compor uma estrutura comum.
5. **Montagem do resultado:** as informações são reunidas em um objeto que concentra os dados históricos, geográficos e de endereço.
6. **Apresentação:** o Express encaminha os dados para os templates EJS, que renderizam as informações na interface.

Essa organização permite separar a comunicação com as fontes externas do tratamento dos dados e da apresentação ao usuário.

## Como executar o projeto localmente

### Pré-requisitos

- [Node.js](https://nodejs.org/) instalado.
- npm (gerenciador de pacotes do Node.js).
- Git para clonar o repositório.

### 1. Clone o repositório

```bash
git clone https://github.com/pfischer-dev/Projeto---Memoria-do-Local.git
```

### 2. Entre na pasta do projeto

```bash
cd Projeto---Memoria-do-Local
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Inicie o servidor

```bash
node index.js
```

### 5. Acesse a aplicação

Abra o navegador no endereço:

```text
http://localhost:3000
```

## Aprendizados e desafios técnicos

O desenvolvimento do Memória do Lugar tem sido uma oportunidade de aprofundar conhecimentos em JavaScript e desenvolvimento Back-end, especialmente na integração de diferentes serviços.

Entre os principais aprendizados e desafios estão:

- Estruturação de aplicações utilizando Node.js e Express.
- Criação e organização de rotas.
- Separação de responsabilidades entre arquivos e módulos.
- Consumo de APIs externas utilizando Axios.
- Tratamento de requisições assíncronas e possíveis falhas de comunicação.
- Análise e interpretação de respostas em JSON.
- Padronização de dados provenientes de diferentes fontes.
- Utilização de parâmetros de consulta e identificação de diferentes tipos de entrada.
- Integração de dados geográficos, estatísticos e históricos.
- Renderização dinâmica de informações utilizando EJS.

Um dos principais desafios do projeto é justamente reunir informações provenientes de fontes diferentes, que possuem estruturas, critérios e níveis de detalhamento distintos.

## Evolução planejada — versão 2.0

A próxima etapa do projeto pretende explorar novas possibilidades de pesquisa e contextualização das informações.

Uma das ideias é integrar recursos de Inteligência Artificial de maneira opcional, permitindo que o usuário escolha quando deseja utilizar esse recurso.

A intenção não é substituir as fontes de dados por respostas geradas por IA, mas utilizar a tecnologia como uma camada complementar para:

- Interpretar consultas mais complexas.
- Relacionar informações provenientes de diferentes fontes.
- Produzir contextualizações históricas mais naturais.
- Facilitar a compreensão dos dados apresentados.
- Auxiliar na exploração de informações relacionadas à localidade pesquisada.

A proposta também considera uma arquitetura baseada em recuperação de informações (RAG), na qual os dados seriam previamente obtidos de fontes selecionadas e utilizados como referência para a geração de respostas contextualizadas.

A utilização opcional da IA também permitiria controlar seu acionamento e evitar custos desnecessários com serviços externos.

### Acervo de imagens históricas

Outra possibilidade de evolução é a criação de um acervo de imagens históricas relacionadas às localidades pesquisadas.

A ideia é reunir registros fotográficos que ajudem a contar a história dos lugares, permitindo observar transformações urbanas, arquitetônicas e sociais ao longo do tempo.

Esse acervo deverá considerar a identificação das fontes originais, autoria, período de produção e informações de direitos autorais e licenciamento de cada imagem.

Essas funcionalidades fazem parte do planejamento e ainda não estão implementadas na versão atual.

## Status do projeto

<em>Em desenvolvimento.</em>

O Memória do Lugar é um projeto em construção, com funcionalidades já implementadas e outras em fase de aprimoramento e planejamento.

O desenvolvimento é contínuo, buscando melhorar a confiabilidade das informações, ampliar as fontes consultadas e evoluir a experiência de pesquisa.

---

## Autor

**Paulo Fischer**

Estudante de Análise e Desenvolvimento de Sistemas, em transição da área de fotografia e audiovisual para o desenvolvimento de software.

Este projeto representa parte da minha trajetória de aprendizado e da busca por aplicar tecnologia na organização, exploração e valorização da memória dos lugares.

- GitHub: [pfischer-dev](https://github.com/pfischer-dev)
- LinkedIn: [Paulo Fischer](https://www.linkedin.com/)

---

*Memória do Lugar — História que Conecta.*
