# Meu Controle Financeiro

Aplicativo web responsivo (PWA) para controle pessoal de receitas, despesas, cartões, contas pendentes e metas.

## Como usar no iPhone
1. Publique os arquivos deste pacote em uma hospedagem HTTPS (por exemplo, GitHub Pages).
2. Abra o endereço publicado no Safari do iPhone.
3. Toque em Compartilhar > Adicionar à Tela de Início.
4. Abra pelo novo ícone.

## Dados e privacidade
- Os registros ficam no armazenamento local do navegador/aparelho (localStorage).
- Não há conta, sincronização em nuvem ou envio automático dos dados.
- Exporte um backup JSON periodicamente e guarde-o em local seguro.
- Limpar os dados do Safari ou trocar de aparelho pode apagar os registros; restaure usando o backup.
- Não cadastre senhas, número completo de cartão ou código de segurança.

## Arquivos
- `index.html`: aplicativo.
- `manifest.webmanifest`: configuração de instalação.
- `sw.js`: cache básico para uso offline após a primeira abertura.
- `icon.svg`: ícone.
