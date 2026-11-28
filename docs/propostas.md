# Propostas e ideias em aberto

> As ideias discutidas com o professor que ainda não viraram trabalho. Cada uma diz de onde veio, o que já se decidiu e o
> que falta decidir. Quando uma proposta for aprovada, ela sai daqui e vira um plano próprio (como o
> [plano-react.md](plano-react.md)) ou entra direto no [ESTADO.md](../ESTADO.md).
> Última atualização: 2026-11-28.

## 1. Um repositório-modelo com tutor de IA para a disciplina

**De onde veio (2026-11-28):** no próximo semestre, os alunos vão construir um app parecido com o Passaporte. O professor
quer comandos que guiem a implementação do começo ao fim, no espírito do
[AI Tutor do Angular](https://angular.dev/ai/ai-tutor), sem o processo completo do
[UTF-SDD](https://github.com/utfpr-gp/utf-sdd-template).

### O que já está decidido

- **Um repositório-modelo no GitHub** ("Use this template"), independente do UTF-SDD. Nome provisório:
  `utfpr-gp/volta-ao-mundo-tutor`. O livro ganha uma página apontando para ele.
- **Do UTF-SDD, copiar (sem depender dele):** o miolo dos comandos e agentes em `.agents/`, com cascas para Claude Code,
  Cursor, Antigravity e OpenCode; o tutor sem poder de escrita; o simulado oral (`prova`).
- **Do UTF-SDD, deixar de fora:** PRD, backlog, jornadas, design e arquitetura. O livro já decidiu tudo isso.
- **O UTF-SDD continua útil** se a disciplina tiver uma segunda parte com um produto próprio de cada aluno, depois do app
  guiado.

### O formato de cada módulo (do tutor do Angular)

O prompt do tutor do Angular é aberto (MIT, `angular/angular-cli`, arquivo
`packages/angular/cli/src/commands/mcp/resources/ai-tutor.md`). O ciclo dele, adaptado:

1. **Conceito:** o porquê e o quê, com o link do capítulo do livro para ler antes.
2. **Exemplo genérico:** nunca o código do projeto do aluno.
3. **Exercício pelo destino:** "objetivo" e "o que você deve ver na tela", sem passo a passo.
4. **A IA espera.** Dica só quando pedida; pedida de novo, vira o passo a passo.
5. **Conferência:** testes do módulo e leitura do código pela IA, que explica o que viu.

A IA não escreve o código do aluno. A exceção é "pular", que mostra o código, aplica só com confirmação e fica registrada.

### Lapidar o escopo: o app do aluno parecido com o Passaporte

**Ideia do professor:** o próprio repositório ajuda o aluno a escolher e afinar o tema, sempre sugerindo algo bem
parecido com o Passaporte, para que cada capítulo do livro valha para o app dele.

- O primeiro comando (`/vm-comecar`) conduz uma conversa curta: o aluno traz uma ideia ou escolhe uma sugestão, e o tutor
  confere se ela tem as mesmas peças do Passaporte. Se tiver peça demais ou de menos, o tutor propõe o ajuste.
- As peças que o tema precisa ter, e o que cada uma vira no tema do aluno:

| Peça do Passaporte | Capítulos | Exemplo no tema "Estante" |
| --- | --- | --- |
| Um catálogo público de itens (os países), vindo de uma API sem chave | 11, 29 | Os livros |
| Um item com detalhes e abas (visão geral, clima, anotações) | 23–25, 41 | O livro, com sinopse, autor e anotações |
| Marcar itens (visitado, quero conhecer) e o progresso | 9, 15, 33 | Lido, quero ler, e quantos já li |
| Um diário com formulário validado (viagem: país, data, dias, transporte) | 34–36 | Uma leitura: livro, início, páginas, formato |
| Login e dados de cada pessoa no Supabase | 37–40 | A estante de cada leitor |
| Um resumo com gráfico | 42, 45 | Páginas lidas por mês |
| Uma API externa sem chave para enriquecer o item (Open-Meteo) | 32 | A capa, da Open Library |

- **Sugestões de tema** a conferir uma a uma antes de oferecer (cada uma precisa de dados públicos sem chave, com licença
  clara): Estante (livros), Receitas, Trilhas e parques, Museus, Jogos de tabuleiro, Plantas.
- **Os dados:** o caminho mais seguro é o do livro, uma base estática gerada uma vez (como a `paises.json`, que vem do
  Wikidata). O modelo pode trazer bases prontas para os temas sugeridos; um tema próprio do aluno precisa de uma base que o
  tutor ajude a montar.
- **O resultado** vai para `tutor/escopo.md`: o tema, a tabela de peças traduzida e os nomes no código. O tutor usa esse
  arquivo para traduzir o exercício de cada capítulo para o app do aluno ("no Passaporte, a lista de países; no seu app, a
  lista de livros").
- **O cuidado:** os testes de conferência precisam valer para qualquer tema. A saída é testar pelo contrato da tela
  (atributos `data-*` combinados no `escopo.md`, como `[data-item]` e `[data-progresso]`), e não pelos textos do
  Passaporte.

### Comandos propostos

| Comando | O que faz |
| --- | --- |
| `/vm-comecar` | Lapida o escopo, escolhe o nível e confere o ambiente |
| `/vm-modulo [n]` | Apresenta o próximo módulo (ou o de número `n`) |
| `/vm-dica` | Uma dica; repetido, vira o passo a passo |
| `/vm-conferir` | Roda os testes do módulo, lê o código e explica o que viu |
| `/vm-onde` | Mostra o mapa do progresso |
| `/vm-explicar <arquivo ou conceito>` | Explica, sem escrever nada |
| `/vm-pular` | Aplica o módulo com confirmação e registra |
| `/vm-prova` | Simulado oral sobre o código do aluno, para a defesa |

### Conferência e registro

- **Testes de conferência por módulo** (`npm run conferir -- 9`) e build. A IA explica; os testes decidem. A avaliação fica
  reprodutível, o que o tutor do Angular não tem.
- **Um workflow do GitHub Actions** roda os testes a cada push: o professor acompanha a turma pelos checks.
- **Um commit por módulo** (`módulo 9: signals`) e o `tutor/progresso.md` com as dicas pedidas e os módulos pulados.

### O que falta decidir

1. Todos fazem o Passaporte, ou cada um escolhe um tema (proposta: tema à escolha, sempre lapidado para ficar parecido
   com o Passaporte).
2. Quem escreve o código (proposta: o aluno; a IA só aplica quando ele pede para pular).
3. Só o app guiado no semestre, ou o app guiado e depois um projeto próprio com o UTF-SDD.
4. Angular só, ou o miolo já neutro para receber o livro de React (seção 2).
5. Quais ferramentas a turma vai usar (as quatro do UTF-SDD, ou menos).

## 2. Um livro de React na mesma plataforma

**De onde veio (2026-11-26):** dar à turma a escolha entre Angular e React. A spec completa está em
[plano-react.md](plano-react.md): dois livros, um tronco comum de 13 capítulos, o React com o React Router em modo
framework, a tabela dos 50 capítulos e seis decisões em aberto (seção 9 da spec). O modelo de PR já foi ajustado para os
dois livros.

## 3. Melhorias no livro de Angular

- **A raiz do Passaporte (`/`) é só uma página de redirecionamento.** Com a pré-renderização (capítulo 46), a rota vazia
  vira `Redirecting to /paises`, sem o link do manifesto e sem conteúdo. Isso pesou em dois capítulos: no 48, a regra
  `/* → /index.html` virou um laço, e no 50 o PWABuilder deu "Missing Name" na raiz. Avaliar uma página inicial de
  verdade no Passaporte (ou a lista de países em `/`), a partir de uma etapa nova, com o cuidado de não reescrever os
  capítulos já publicados.
- **A demonstração no Render usa os valores de exemplo:** o `SITE_URL` (`og:url` e `sitemap.xml` apontam para
  `SEU-PASSAPORTE.onrender.com`) e o Supabase (o login não funciona). Avaliar um projeto Supabase de demonstração e o
  endereço real no `SITE_URL` da demonstração, sem mudar a etapa de quem lê.
- **O pacote Android do capítulo 50 não foi instalado num celular.** Conferir num aparelho de verdade (sem e com o
  `assetlinks.json`) e trocar o parágrafo que avisa disso pela observação real.
- **A trilha "Para ir além"** do projeto (SSR com servidor Node, animações, IA no desenvolvimento Angular) não está no
  catálogo. O capítulo de IA pode apresentar o servidor MCP do Angular CLI, o AI Tutor do Angular e o tutor da seção 1.
- **A largura em 375 px:** o `ESTADO.md` ainda lista a dica do `<vm-term>` alargando 17 capítulos, mas a correção entrou
  com o PR #37, e os capítulos 48 a 50 mediram 375 px. Medir de novo todos os capítulos e tirar o item do `ESTADO.md`.

## 4. O back-end

O professor quer conversar sobre o back-end (combinado em 2026-11-26). Ainda não discutido.

## 5. Pendências de operação

- Apagar no painel do Render os serviços de teste `passaporte-volta-ao-mundo-k64a` e `passaporte-teste-404` (as
  ferramentas usadas não apagam serviços).
- A chave de assinatura do pacote Android da demonstração ficou só na pasta de rascunho de uma sessão e não foi para o
  Git. Um pacote novo da demonstração vai pedir outra chave e um `assetlinks.json` novo.
