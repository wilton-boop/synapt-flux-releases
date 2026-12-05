# Synapt Flux — versões

## Baixar e instalar

Baixe o **SynaptFlux-Setup-<versão>.exe** da versão mais recente em
https://github.com/wilton-boop/synapt-flux-releases/releases/latest e execute. Não precisa de
administrador nem de outros programas. Como o instalador ainda não tem certificado de assinatura, o
Windows pode mostrar "O Windows protegeu o computador": clique em **Mais informações → Executar assim
mesmo**. Depois de instalado, o Synapt Flux se atualiza sozinho.

Política de privacidade: [PRIVACIDADE.md](PRIVACIDADE.md). Código-fonte do aria2 modificado (GPL):
[fonte/aria2](fonte/aria2).



Este repositório só publica as versões do **Synapt Flux** (na aba *Releases*).
O aplicativo consulta `versao.json` da versão mais recente para saber se há atualização:

https://github.com/wilton-boop/synapt-flux-releases/releases/latest/download/versao.json

Cada pacote é assinado (Ed25519); o Synapt Flux só instala uma atualização se o SHA-256 e a
assinatura conferirem com a chave pública embutida nele.

Componentes de terceiros distribuídos nos pacotes: aria2 (GPL-2.0, código-fonte em
https://github.com/aria2/aria2), yt-dlp (Unlicense, https://github.com/yt-dlp/yt-dlp) e
FFmpeg (GPL, compilação de https://www.gyan.dev/ffmpeg/builds/, código em https://ffmpeg.org).