# Propostas e ideias em aberto

> As ideias discutidas com o professor que ainda não viraram trabalho. Cada uma diz de onde veio, o que já se decidiu e o
> que falta decidir. Quando uma proposta for aprovada, ela sai daqui e vira um plano próprio (como o
> [plano-react.md](plano-react.md)) ou entra direto no [ESTADO.md](../ESTADO.md).
> Última atualização: 2026-11-28 (respostas do professor às decisões do tutor).

## 1. Um repositório-modelo com tutor de IA para a disciplina

**De onde veio (2026-11-28):** no próximo semestre, os alunos vão construir um app parecido com o Passaporte. O professor
quer comandos que guiem a implementação do começo ao fim, no espírito do
[AI Tutor do Angular](https://angular.dev/ai/ai-tutor), sem o processo completo do
[UTF-SDD](https://github.com/utfpr-gp/utf-sdd-template).

### O que já está decidido

- **A disciplina é o app (2026-11-28):** cada aluno constrói um app parecido com o Passaporte e precisa saber explicar os
  indicadores do checklist da disciplina (`utf-disciplinas/angular`, 33 IDs; a defesa usa as quatro perguntas de cada ID
  e o "E se eu tirar?"). Não há segunda parte com o UTF-SDD.
- **O objetivo de aprendizagem (palavras do professor, 2026-11-28):** aprender os conceitos para falar com a IA num nível
  mais alto e saber o que pedir ("quero interpolação", "quero um service", "quero autenticação com JWT"), em vez de pedir
  uma funcionalidade e deixar a IA fazer do jeito dela. O risco que isso evita: um app que o aluno não sabe explicar nem
  entender, ou que fica ruim, e uma IA que troca sozinha o mecanismo (outra forma de autenticação, outro tipo de
  formulário).
- **Quem escreve o código é a IA, dirigida pelo aluno com os conceitos.** O aluno escreve o pedido; a IA implementa só o
  que foi pedido; o aluno explica o que saiu.
- **Um repositório-modelo no GitHub** ("Use this template"), independente do UTF-SDD. Nome provisório:
  `utfpr-gp/volta-ao-mundo-tutor`. O livro ganha uma página apontando para ele.
- **Do UTF-SDD, copiar (sem depender dele):** o miolo dos comandos e agentes em `.agents/`, com cascas para Claude Code,
  Cursor, Antigravity e OpenCode; o tutor sem poder de escrita; o simulado oral (`prova`).
- **Do UTF-SDD, deixar de fora:** PRD, backlog, jornadas, design e arquitetura. O livro já decidiu tudo isso.

- **O escopo é praticamente o Passaporte (2026-11-28).** O aluno escolhe o tema, mas o método poda: o que estiver a
  mais ou diferente do que o livro explica sai. Sem funcionalidades extras, para o livro valer capítulo a capítulo e não
  complicar.
- **Só Angular por enquanto (2026-11-28).** Se o livro de React vier, ele será separado; o tutor foca no livro de Angular.
- **Cinco ferramentas (2026-11-28):** a turma usa Claude Code, Codex, Antigravity, OpenCode e Cursor. O miolo fica em
  `.agents/`, com uma casca para cada uma. A conferir antes de montar: onde o Codex lê comandos personalizados no projeto
  (ele lê o `AGENTS.md`; os prompts personalizados que conheço ficam na pasta do usuário, e não do projeto) e como cada
  uma tira a ferramenta de escrita do tutor.

### O ciclo de cada módulo: pedido por conceitos

Um módulo por capítulo (a partir do 5; os quatro primeiros são leitura). Do
[tutor do Angular](https://angular.dev/ai/ai-tutor) (prompt aberto, MIT, em `angular/angular-cli`,
`packages/angular/cli/src/commands/mcp/resources/ai-tutor.md`) vem a ideia de explicar, mostrar um exemplo genérico e
descrever o exercício pelo destino. A diferença é que aqui o aluno não digita o código: ele **escreve o pedido**.

1. **Ler o capítulo** do livro (o tutor manda o link) e o conceito explicado pelo tutor, com um exemplo genérico, nunca o
   código do app do aluno.
2. **O objetivo do módulo, pelo destino:** o que deve aparecer na tela, sem passo a passo.
3. **O aluno escreve o pedido** à IA, com os conceitos do módulo ("a lista de livros num signal, mostrada com `@for` e
   `track` pelo id").
4. **O tutor confere o pedido antes de qualquer código.** Se faltar conceito ("faz a lista"), ele não implementa: pergunta
   de volta ("de onde vêm os livros? como o Angular sabe qual item é qual ao atualizar?"), sem dar a resposta. Dica só
   quando pedida.
5. **A IA implementa exatamente o pedido**, seguindo a constituição (abaixo).
6. **Conferência:** testes do módulo, a checagem dos conceitos no código e a leitura do diff pelo tutor, que explica o que
   saiu, arquivo por arquivo.
7. **As quatro perguntas** de cada indicador do módulo, no simulado (`/vm-prova`).

### A constituição: a IA não escolhe sozinha

Um arquivo de regras (como o `utf-rules.md` do UTF-SDD) que vale para todo pedido:

- Implementar só o que foi pedido, com os conceitos que foram pedidos.
- Seguir o que o checklist exige, sem trocar: formulário é Reactive Forms (ID24), e não Signal Forms; autenticação é a do
  Supabase Auth, com o JWT (ID21), e não outra; service com `inject()` (ID15); e assim por diante, numa tabela no próprio
  arquivo.
- Se o pedido deixar uma decisão em aberto, **perguntar**, e não decidir. Se achar que há um caminho melhor, dizer, e não
  fazer.
- Nunca adicionar biblioteca, mecanismo ou padrão que não foi pedido.

### Carimbos que validam conceitos

O carimbo do site (o desafio, guardado só no navegador) é autoavaliação: serve para estudar, mas não prova nada. Para a
disciplina, o carimbo de cada indicador fica **no repositório do aluno** e só sai com três provas:

1. **O conceito presente no código**, conferido por teste ou por checagem automática (o `@for` tem `track`; o service é
   pedido com `inject()` em duas telas que não são pai e filho; o formulário tem `Validators` e o botão desligado).
2. **O pedido** que o aluno escreveu, registrado (mostra que o conceito veio dele, e não da IA).
3. **As quatro perguntas** respondidas no simulado do tutor: o conceito, a motivação, a anatomia e o "E se eu tirar?".

Tudo vai para `tutor/carimbos.md`, com os links de cada ID, no mesmo formato do mapa da Entrega 2. O workflow do GitHub
Actions confere os itens 1 e 2 a cada push; o professor confere o 3 na defesa.

### O checklist e os capítulos

- O repositório-modelo traz a tabela **ID → capítulo do livro → módulo → como conferir no código**. Ela fica no
  repositório, e não no site: o site não cita disciplina nem checklist (regra 5 do `AGENTS.md`).
- O professor está aberto a mudar o checklist para contemplar os dois frameworks (seção 2). Proposta: cada ID passa a ter
  também "o pedido" (os conceitos que o aluno deve saber nomear) e "a prova no código". Assim, o mesmo ID vale para
  Angular e para React, com o pedido e a prova de cada livro.

### Lapidar o escopo: o app do aluno parecido com o Passaporte

**Ideia do professor:** o próprio repositório ajuda o aluno a escolher e afinar o tema, sempre sugerindo algo bem
parecido com o Passaporte, para que cada capítulo do livro valha para o app dele. **Decidido (2026-11-28):** o tema
tem de ser praticamente igual ao Passaporte; o `/vm-comecar` poda tudo o que estiver a mais ou diferente do que o livro
explica (uma peça a mais, como pagamento ou chat, sai; uma peça diferente, como mapa no lugar de lista, volta para o
formato do livro).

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
| `/vm-comecar` | Lapida o escopo, confere o ambiente e cria o `tutor/escopo.md` |
| `/vm-modulo [n]` | Apresenta o próximo módulo (ou o de número `n`): conceito, exemplo genérico e objetivo |
| `/vm-pedido` | Recebe o pedido do aluno, confere os conceitos e, se estiver completo, manda implementar |
| `/vm-dica` | Uma dica para o pedido (nunca o pedido pronto) |
| `/vm-conferir` | Roda os testes e a checagem de conceitos do módulo, e explica o diff |
| `/vm-explicar <arquivo ou conceito>` | Explica, sem escrever nada |
| `/vm-onde` | Mostra o mapa dos módulos e dos carimbos |
| `/vm-prova [ID]` | Simulado das quatro perguntas, por indicador |

### Conferência e registro

- **Testes e checagens de conceito por módulo** (`npm run conferir -- 9`) e o build. A IA explica; os testes decidem. A
  avaliação fica reprodutível, o que o tutor do Angular não tem.
- **Um workflow do GitHub Actions** roda tudo a cada push: o professor acompanha a turma pelos checks.
- **Um commit por módulo** (`módulo 9: signals`), com o pedido do aluno no corpo do commit, e o `tutor/progresso.md` com
  as dicas pedidas.

### O carimbo no repositório e a nota: três desenhos

O professor pediu mais detalhes antes de decidir (2026-11-28). Hoje, na Entrega 2, cada equipe marca o ID no
`docs/checklist.md`, monta à mão o mapa com o link do código de cada ID e defende no vídeo as quatro perguntas.

| | A. O carimbo substitui o mapa | B. O carimbo se soma ao mapa | C. O carimbo vira o mapa e o portão da defesa |
| --- | --- | --- | --- |
| O que o aluno faz | Só junta carimbos; não monta mapa | Junta carimbos e monta o mapa | Junta carimbos; o mapa sai sozinho do `tutor/carimbos.md` |
| O que dá a nota | As três provas do carimbo | O mapa e o vídeo, como hoje; o carimbo é extra | O vídeo, como hoje, só dos IDs com carimbo |
| O que o professor confere | Os checks do GitHub e o simulado registrado | Tudo de hoje, mais os carimbos | Os checks (quais IDs podem ser defendidos) e o vídeo |
| A favor | Menos trabalho para todos | Nada muda na avaliação de hoje | O trabalho manual some, e a nota continua no que só o aluno faz: explicar |
| Contra | O simulado é feito com a IA, e a IA pode ser contornada (o aluno pede para ela responder) | Trabalho dobrado; o carimbo vira burocracia | Precisa das checagens automáticas de todos os IDs antes do semestre |

**Decidido (2026-11-28): C.** O professor escolheu o desenho C e manteve as **três entregas de hoje, cada uma com o seu
vídeo** explicando os IDs. Os vídeos continuam sendo o centro da avaliação; o carimbo verde é a condição para um ID
entrar no vídeo. Como era a recomendação: as provas automáticas (o conceito no código e o pedido registrado) servem de portão: um ID só pode
ser defendido se o carimbo dele estiver verde. A nota continua na explicação do aluno, que a IA não faz por ele. O
simulado das quatro perguntas fica como treino, e não como nota. Antes de decidir: o checklist vai ser revisto, e cada ID
revisto precisa dizer como se prova no código, ou não tem como virar carimbo.

### O que falta decidir

1. A revisão do checklist (o professor vai rever; sem resposta por ora). Ela decide também se cada ID ganha "o pedido" e
   "a prova no código".
2. Quais IDs cabem em cada uma das três entregas, no formato novo (hoje: E1 com 1, 2, 26, 29, 30 e 31; E2 com 19 IDs;
   E3 com 3, 19, 21, 22, 23, 27, 28 e 32). Depende da revisão do checklist e de como os módulos do tutor se distribuem
   pelo semestre.

## 2. Um livro de React na mesma plataforma

**De onde veio (2026-11-26):** dar à turma a escolha entre Angular e React. **Em 2026-11-28:** ainda em aberto se
haverá dois livros separados; por ora, o foco é o livro de Angular. A spec completa está em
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

- **Uma caixa "Como pedir à IA" em cada capítulo** (veio da seção 1): o vocabulário do capítulo e um pedido vago ao lado
  de um pedido bom (por exemplo, "faz o login" contra "login com e-mail e senha no Supabase Auth, a sessão num signal, e um
  guard que espera a sessão antes de decidir"). O desafio ganha uma pergunta do tipo "qual destes pedidos leva ao que você
  quer?". Vale para qualquer leitor, sem citar a disciplina. Um componente novo, `<vm-ask-ai>`, e uma revisão dos 50
  capítulos.

## 4. O back-end

O professor quer conversar sobre o back-end (combinado em 2026-11-26). Ainda não discutido.

## 5. Pendências de operação

- Apagar no painel do Render os serviços de teste `passaporte-volta-ao-mundo-k64a` e `passaporte-teste-404` (as
  ferramentas usadas não apagam serviços).
- A chave de assinatura do pacote Android da demonstração ficou só na pasta de rascunho de uma sessão e não foi para o
  Git. Um pacote novo da demonstração vai pedir outra chave e um `assetlinks.json` novo.
