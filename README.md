# Finanças

Controle financeiro pessoal e do consultório: lançamentos, parcelas automáticas, cartões,
tetos por categoria, metas, acerto entre duas pessoas e visão anual.

É uma página estática (HTML) que guarda os dados no Firebase (Firestore) e pede login
por e-mail e senha. Nenhum dado financeiro fica neste repositório.

## Configuração (uma vez, cerca de 10 minutos)

1. Acesse https://console.firebase.google.com com a sua conta Google e crie um projeto
   (pode desativar o Google Analytics).
2. No menu **Criação > Firestore Database**, clique em **Criar banco de dados**,
   escolha o local `southamerica-east1 (São Paulo)` e o **modo de produção**.
3. No menu **Criação > Authentication**, clique em **Vamos começar**, ative o provedor
   **E-mail/senha** e, na aba **Usuários**, adicione os dois usuários (e-mail e senha de cada um).
4. Em **Firestore Database > Regras**, apague o conteúdo, cole o do arquivo
   `firestore.rules`, troque os dois e-mails de exemplo pelos e-mails do passo 3
   e clique em **Publicar**.
5. Em **Visão geral do projeto > ícone de engrenagem > Configurações do projeto**,
   na seção **Seus aplicativos**, clique no ícone `</>` (Web), dê um nome e registre.
   Copie os valores de `firebaseConfig` para o arquivo `firebase-config.js`.
6. Em **Authentication > Configurações > Domínios autorizados**, adicione o endereço
   onde o app está publicado (por exemplo `usuario.github.io`).

## No celular

Abra o endereço do app no Safari (iPhone) ou no Chrome (Android), toque em
**Compartilhar > Adicionar à Tela de Início**. Ele passa a abrir em tela cheia, como um app.

## Primeiro uso

- Em **Cartões**, cadastre cada cartão com o dia de fechamento e o de vencimento.
  Marque "É o cartão de outra pessoa" nos cartões de repasse.
- No rodapé, em **Editar nomes**, informe os nomes das duas pessoas.
