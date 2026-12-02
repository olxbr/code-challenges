# Desafio Técnico — Mobile

## Objetivo

Construa um app mobile nativo de um **marketplace de anúncios**, onde pessoas podem publicar anúncios e consultar os já publicados. Você escolhe a plataforma: Android ou iOS.

O enunciado descreve o que o app precisa resolver, mas não existe uma única resposta esperada. Você tem liberdade para tomar decisões de experiência, arquitetura e engenharia que façam sentido para a sua solução, desde que bem embasadas e explicadas.

### 1. Listar anúncios

A listagem deve oferecer:

- paginação;
- filtro por categoria;
- busca textual por título e descrição.

Você decide como esses controles interagem, como a paginação aparece para a pessoa e o que acontece com a lista quando a tela gira ou quando ela volta de outra tela.

### 2. Criar anúncio

Permita a publicação de um novo anúncio respeitando os campos e regras do contrato da API. A imagem é uma URL digitada: não há seletor de foto nem upload.

A pessoa usuária deve entender o resultado da operação e conseguir encontrar o anúncio publicado na listagem.

### 3. Experiência de uso

Pense no app como um produto real:

- ele será usado em telas de tamanhos diferentes, em retrato e paisagem, com fonte ampliada e leitor de tela — busque torná-lo fácil de usar por qualquer pessoa;
- a API apresenta variações reais de resposta e disponibilidade, e o app depende de rede e de conteúdo externo; decida como ele deve reagir a esses momentos e orientar quem está usando.

## Referência visual

Priorizamos funcionalidade a acabamento visual: um app que cria, lista, pagina, filtra e trata erro, vale mais do que uma interface polida com fluxos incompletos. As telas são referência de fluxo e de informação, não de acabamento.

As telas abaixo são ponto de partida. Não são uma especificação fechada: siga, adapte ou proponha outro caminho, e saiba justificar.

![Tela de listagem de anúncios](./Mercado_Local_Anuncios.png)

![Tela de criação de anúncio](./Mercado_Local_Criar_Anuncio.png)

## A API

Você vai consumir uma API local que fornecemos, na pasta [`api-mock`](../api-mock). **Comece pelo [guia para rodá-la](../api-mock/README.md)** e leia a [documentação](../api-mock/API.md), em especial a seção de comportamento operacional.

Trate a API como um serviço externo que você não controla. Não altere o código dela.

### Conectando o app à API

Esta parte só desbloqueia o setup e não entra na avaliação.

Suba a API (`node server.js` ou `docker compose up`). Ela responde em `http://localhost:8788`.

**Android**

1. Com o emulador ou um celular no USB, rode `adb reverse tcp:8788 tcp:8788`. O app chama `http://localhost:8788`.
2. O Android bloqueia HTTP sem criptografia por padrão. No build de debug, libere esse tráfego: `android:usesCleartextTraffic="true"` no `<application>` do manifesto de debug, ou uma network security config que permita só `localhost`.

**iOS**

1. Use o simulador, que enxerga o `localhost` da máquina. O app chama `http://localhost:8788`, sem passo extra.
2. O iOS bloqueia HTTP sem criptografia por padrão (App Transport Security). Libere esse tráfego para `localhost` no build de debug.

Celular físico só é suportado no Android, pelo USB. No iOS, use o simulador.

## Tecnologias

Use a linguagem e o framework nativos da plataforma que escolher. Interface, arquitetura e bibliotecas são livres. O app deve compilar e rodar num emulador ou simulador. Não entregamos esqueleto de projeto.

## O que entregar

Siga as diretrizes do [README principal](../../README.md): código funcional, `DECISIONS.md`, `AI_USAGE.md` e testes dos fluxos que considerar críticos.

O `README.md` do seu repositório diz como compilar e rodar, com as versões das ferramentas de build. O endereço da API fica num único ponto configurável no build, com `http://localhost:8788` como padrão. Não use os dados do mock no código do app.

O app deve consumir a API por HTTP, lidando com os problemas que ela apresenta sem corrigi-los nem contorná-los no mock. Existem várias formas, cada uma com seus tradeoffs, e queremos entender a sua escolha.
