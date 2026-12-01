# O meu diário: instalar no telemóvel

A app precisa de estar num endereço https para o Android a deixar instalar. O GitHub Pages é gratuito e fica para sempre.

## 1. Pôr a app online (uma vez, ~5 minutos, melhor no computador)

1. Cria uma conta em github.com (se ainda não tiveres).
2. Carrega em **+ → New repository**. Nome: `diario`. Escolhe **Public** e carrega em **Create repository**.
3. Carrega em **uploading an existing file** e arrasta para lá todos os ficheiros desta pasta:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`.
   Depois carrega em **Commit changes**.
4. Vai a **Settings → Pages**. Em *Branch* escolhe `main` e `/ (root)` e carrega em **Save**.
5. Ao fim de 1 ou 2 minutos aparece o endereço: `https://O-TEU-NOME.github.io/diario/`

## 2. Instalar no Android

1. Abre esse endereço no **Chrome** do telemóvel.
2. Menu ⋮ → **Instalar app** (ou "Adicionar ao ecrã principal").
3. O ícone aparece junto às outras apps. Abre em ecrã inteiro e funciona sem internet.

## 3. Passar os dados que já tens no Claude

1. Abre o diário no Claude, desce até **Cópia de segurança** e carrega em **Exportar dados**.
2. Envia o ficheiro `diario-AAAA-MM-DD.json` para o telemóvel (Google Drive, email…).
3. Na app instalada, carrega em **Importar cópia** e escolhe o ficheiro.

## Cópias de segurança

Os dados ficam guardados só no telemóvel. Se desinstalares a app ou limpares os dados do Chrome, perdes tudo.
Carrega em **Exportar dados** de vez em quando: no Android abre o menu de partilha, por isso podes guardar
diretamente no Google Drive. O cartão fica com contorno dourado quando a última cópia tem mais de 14 dias.

## Atualizar a app mais tarde

Substitui os ficheiros no GitHub e, no `sw.js`, muda `diario-v1` para `diario-v2`.
A versão nova aparece na segunda vez que abrires a app. Os teus dados não são apagados.
