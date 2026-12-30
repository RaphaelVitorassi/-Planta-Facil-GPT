# Planta Fácil — versão independente

Editor de plantas baixas em HTML, com salvamento local no navegador e suporte a instalação como aplicativo (PWA).

## Publicar no GitHub Pages
1. Abra **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)`; salve.
4. Aguarde a publicação e abra o endereço HTTPS gerado no Chrome do celular.
5. Use o menu do Chrome → **Instalar app** ou **Adicionar à tela inicial**.

## Uso offline e dados
A primeira abertura deve ocorrer com internet para instalar os arquivos em cache. Depois, o editor pode abrir offline. Os projetos ficam salvos no armazenamento local do navegador/aparelho. Exporte o JSON periodicamente como cópia de segurança; limpar os dados do navegador pode apagar os projetos.

## Independência
Este repositório é separado do projeto Claude. O editor não depende do ambiente Claude para salvar arquivos: os downloads usam APIs nativas do navegador.
