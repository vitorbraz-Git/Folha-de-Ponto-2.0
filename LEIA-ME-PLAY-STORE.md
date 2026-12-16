# Folha de Ponto na Play Store — passo a passo

Este kit tem tudo o que a ficha da loja pede:

- `icone-512.png` — ícone da ficha (512 × 512)
- `imagem-destaque-1024x500.png` — imagem de destaque (1024 × 500)
- `capturas/` — 3 capturas de tela do telefone (1080 × 1920), na ordem
- `politica-de-privacidade.html` — política de privacidade (precisa de um
  link público, veja o passo 3)
- `textos-da-ficha.md` — nome, descrições e categoria para copiar e colar

O projeto Android que gera o arquivo da loja (AAB) está no pacote
`folha-de-ponto-android.zip`, com o guia `LEIA-ME-ANDROID.md` dentro dele.

## Antes de tudo: teste o PDF no celular

O projeto Android já vem adaptado para o PDF e a cópia dos dados: dentro
do aplicativo, esses botões abrem a **tela de compartilhar do Android**
para guardar ou enviar o arquivo, em vez de baixar pelo navegador. Mesmo
assim, teste no seu celular antes do teste fechado (passo a passo no guia
do projeto Android) e não prometa na ficha o que ainda não foi confirmado
no aparelho.

## Passo 1 — Conta de desenvolvedor (US$ 25, uma vez só)

1. Acesse https://play.google.com/console e entre com sua conta Google.
2. Pague a taxa de **US$ 25 uma única vez**. A mesma conta serve para todos
   os seus aplicativos (bingo, afinador e folha de ponto).
3. Complete a verificação de identidade que o Google pede. Pode levar
   alguns dias, então comece por aqui.

## Passo 2 — Decida o preço ANTES de publicar

Aplicativo publicado **gratuito não pode virar pago depois**. Se a ideia é
ganhar dinheiro com a folha de ponto, escolha antes: pago para baixar,
grátis com compra dentro do aplicativo, ou grátis com anúncios (anúncio e
compra exigiriam mudanças no aplicativo). Se for para divulgar seu trabalho,
grátis está ótimo.

## Passo 3 — Política de privacidade com link público

A Play Store exige um **link** (URL) da política de privacidade, não o
arquivo solto. O arquivo `politica-de-privacidade.html` deste kit já está
pronto — só falta trocar `[SEU E-MAIL]` pelo seu e-mail de contato e
publicar a página. O jeito mais fácil: ela já vai junto no repositório da
folha de ponto no GitHub; depois de ativar o GitHub Pages, o link fica
parecido com
`https://vitorbraz-git.github.io/folha-de-ponto/politica-de-privacidade.html`.
Confira se o link abre antes de colar no Play Console.

## Passo 4 — Criar o aplicativo e preencher a ficha

1. No Play Console, **Criar aplicativo**: nome "Folha de Ponto", idioma
   português (Brasil), aplicativo (não jogo), gratuito ou pago (passo 2).
2. Em **Ficha principal da loja**, cole os textos de `textos-da-ficha.md`,
   envie o ícone, a imagem de destaque e as 3 capturas da pasta `capturas/`.
3. Informe a categoria (Produtividade), o e-mail de contato e o link da
   política de privacidade.
4. Preencha o questionário de **classificação de conteúdo** (é um app de
   produtividade, sem conteúdo sensível) e o **público-alvo** (adultos).

## Passo 5 — Segurança dos dados

No formulário **Segurança dos dados**, declare que o aplicativo **não coleta
nem compartilha dados**: tudo fica só no aparelho, sem cadastro, sem anúncios
e sem análise. Isso combina com a política de privacidade do kit. Se um dia
colocar anúncios ou compras, esse formulário precisa ser atualizado.

## Passo 6 — Enviar o AAB para o teste fechado

1. Gere o **AAB assinado** seguindo o `LEIA-ME-ANDROID.md` do projeto
   Android (a chave de assinatura fica só com você, nunca no GitHub).
2. No Play Console, vá em **Teste → Teste fechado**, crie uma faixa e envie
   o AAB.
3. Conta pessoal nova precisa de **pelo menos 12 testadores inscritos por
   14 dias seguidos** antes de poder pedir a produção. O teste é **por
   aplicativo**: quem testou o bingo precisa entrar também no teste da folha
   de ponto. As mensagens para convidar os testadores já estão prontas em
   `mensagens-para-testadores.md`.
4. Mande o link do teste para os testadores e peça para manterem o
   aplicativo instalado durante os 14 dias.

## Passo 7 — Pedir produção e aguardar a análise

Depois dos 14 dias com os 12 testadores, o Play Console libera o pedido de
acesso à **produção**. Responda às perguntas sobre o teste, envie e aguarde
a análise do Google (pode levar alguns dias). Aprovado, o aplicativo aparece
na Play Store para todo mundo baixar.

## Resumo da ordem

Conta (US$ 25) → decidir preço → política de privacidade no ar → ficha da
loja → segurança dos dados → AAB no teste fechado (12 pessoas, 14 dias) →
pedir produção → análise do Google → publicado.
