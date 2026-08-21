# Espaço Zoe — o que o contador de visitas mede

Uma página só, feita para **uma pessoa**: explicar ao dono do site (https://espacozoe.psc.br)
o que foi ligado quando ele autorizou a "medição de visitas" — principalmente **o que a
ferramenta guarda, e o que ela não guarda, das pessoas que o procuram**.

Terceira do conjunto, no mesmo formato e identidade das anteriores:
[`espacozoe-checklist`](https://github.com/MenteCriativaIA/espacozoe-checklist) (o que faltava
para fechar o site) e [`espacozoe-analytics`](https://github.com/MenteCriativaIA/espacozoe-analytics)
(o passo a passo de criar a conta, hoje concluído).

## Por que ela existe

Ele autorizou por WhatsApp, em uma frase, uma coisa que não viu e não sabia descrever — e é
psicólogo: as pessoas que abrem o site dele estão fragilizadas, e o que se coleta delas é
assunto profissional, não detalhe técnico. Autorizar sem entender é o tipo de coisa que
envenena a confiança depois.

Então a página é, antes de tudo, uma prestação de contas: o que passou a ser registrado, o que
explicitamente **não** é (nome, telefone, e-mail, e nada do que se conversa no WhatsApp), que o
visitante pode recusar, e como desligar tudo — em uma frase, sem discussão.

O resto é uso prático: as três perguntas que os números respondem, por que os oito botões de
WhatsApp são contados separadamente (revela se quem procura vem pela avaliação neuropsicológica
ou pela terapia), como entrar para ver, e por que os primeiros dias vêm vazios.

## Como ela é feita

- **Sem servidor, sem banco, sem JavaScript.** Um arquivo de texto e estilo. As perguntas que
  abrem e fecham usam `<details>`, que é recurso nativo do navegador.
- **Sem rastreador, sem cookie, sem fonte externa** — conferido no navegador: zero requisições
  para fora. A página que explica um contador de visitas não tem contador de visitas.
- **Fora dos buscadores** (`noindex`) — é uma página para um link direto, não para o Google.
- **Sem dado pessoal no código.** Nenhum e-mail, telefone ou documento em texto puro; a página
  se refere ao "seu Gmail" sem escrevê-lo.

Este repositório é público porque o GitHub só serve páginas de repositórios públicos no plano
gratuito. Por isso ele contém **apenas** esta página: o projeto do site vive em repositório
privado separado, e nada de dado de paciente, valor de preço ou documento pessoal entra aqui.
