# Política de privacidade — Synapt Flux (programa e extensão de navegador)

Última atualização: 4 de dezembro de 2026

## Resumo

O Synapt Flux é um gerenciador de downloads que roda **no seu próprio computador**. A extensão de
navegador apenas entrega os downloads que você inicia ao programa Synapt Flux instalado na mesma
máquina. **Nenhum dado é enviado para nós nem para terceiros.** Não há contas, anúncios, rastreamento
ou estatísticas de uso.

## O que a extensão faz com os dados

Quando você inicia um download no navegador, a extensão envia ao programa Synapt Flux, **somente pelo
endereço local do computador (127.0.0.1)**:

- o endereço (URL) do arquivo e o nome sugerido;
- a página de origem (referer) e a identificação do navegador (user-agent);
- os cookies do site **daquele arquivo**, para que o download funcione em sites onde você está logado.

Esses dados nunca saem do seu computador por meio da extensão. O programa usa os cookies apenas para
baixar aquele arquivo e os descarta quando o download termina. Eles não aparecem na interface nem
ficam guardados depois da conclusão.

Janelas anônimas/privadas não são capturadas. Downloads gerados dentro da página (links "blob:" ou
"data:") ficam com o navegador.

## Permissões e por que são necessárias

| Permissão | Uso |
|---|---|
| downloads | perceber quando você inicia um download e entregá-lo ao Synapt Flux |
| downloads.ui (Edge/Chrome) | esconder o balão de downloads do navegador enquanto o Synapt Flux assume |
| cookies | baixar arquivos de sites em que você está logado (os cookies vão só para o programa local) |
| acesso a todos os sites | os downloads podem vir de qualquer site; os cookies lidos são só os do site do arquivo |
| contextMenus | o item "Baixar com Synapt Flux" no botão direito sobre um link |
| storage | guardar as opções da extensão (ligado/desligado, tamanho mínimo) |
| alarms | conferir periodicamente se o Synapt Flux está aberto |

## Atualizações do programa

O programa consulta periodicamente o arquivo público
`https://github.com/wilton-boop/synapt-flux-releases/releases/latest/download/versao.json` para saber
se existe versão nova. Essa consulta não envia dados pessoais (o GitHub recebe o pedido como em
qualquer acesso a uma página). Vídeos do YouTube, quando você escolhe baixá-los, são obtidos
diretamente do YouTube pelo componente yt-dlp.

## Contato

Dúvidas sobre esta política: abra uma *issue* em
https://github.com/wilton-boop/synapt-flux-releases/issues

---

# Privacy policy (English summary)

Synapt Flux runs entirely on the user's computer. The browser extension only hands downloads the
user starts to the Synapt Flux desktop program on the same machine, over the local address
127.0.0.1 (file URL, suggested name, referer, user-agent and the cookies of that file's site, so
downloads from logged-in sites work). No data is sent to the developer or any third party; there is
no tracking, analytics or advertising. Cookies are used only to download that file and are discarded
when it completes. Private/incognito windows are not captured.
