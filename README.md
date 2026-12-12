# Audio Link — downloads

Instaladores públicos para testes. O código do produto permanece privado.

- **[Baixar Audio Link 0.1.19 para Windows 10/11 x64](https://github.com/andipetruzz/audio-link-downloads/releases/download/v0.1.19-beta.1/Audio-Link-0.1.19-Windows-x64-Beta-Setup.exe)**
- [Baixar para Mac Apple Silicon — macOS 13.5+](https://github.com/andipetruzz/audio-link-downloads/releases/download/v0.1.19-beta.1/Audio-Link-0.1.19-macOS-Apple-Silicon-Beta.pkg)
- [Baixar para Mac Intel — macOS 13.5+](https://github.com/andipetruzz/audio-link-downloads/releases/download/v0.1.19-beta.1/Audio-Link-0.1.19-macOS-Intel-Beta.pkg)

[Ver todas as versões e os checksums](https://github.com/andipetruzz/audio-link-downloads/releases). Não precisa de conta no GitHub. Os arquivos “Source code” contêm apenas a documentação e os metadados públicos.

Depois de instalar, abra **Audio Link** nos efeitos VST3 da DAW (ou AU no Mac). Em **Configurações**, escolha **Internet**; clique em **Transmitir** e em **Copiar link**. Use o link no celular, computador ou em uma Fonte de navegador do OBS. O auxiliar inicia sozinho em segundo plano. Um computador novo usa o convite privado de ativação uma vez.

Para atualizar da versão 0.1.2, clique uma vez em **Atualizar** no plugin ou use o download acima. Salve o trabalho, feche a DAW e o antigo Audio Link Conexões, execute o instalador e reabra a DAW. Não precisa desinstalar; configurações e autorização são preservadas. A partir da 0.1.3, o plugin avisa sobre novas versões ao abrir sua interface. Até a 0.1.5, o aviso abre esta página; a partir da 0.1.6, o botão **Atualizar** baixa e abre o instalador sozinho.

A versão 0.1.19 melhora o **controle dos plugins do REAPER pela página de Controle**: no computador e no tablet o plugin abre numa janela flutuante por cima da mesa, que você move e redimensiona; no celular continua em tela cheia. O ReaComp mostra quanto está reduzindo e o nível de entrada atrás do Threshold, o ReaGate mostra o nível do canal contra o Threshold, e o ReaEQ ganhou um espectro ao vivo atrás da curva (precisa de uma faixa armada com monitoramento; sem isso a tela diz por que não há espectro). A página agora avisa quando o REAPER recusa uma mudança, quando um comando se perde, quando um preset está carregando e quando a conexão com o plugin cai. O Ctrl+Z do REAPER desfaz só o ajuste feito pela página, e as mudanças feitas no REAPER chegam mais rápido. Continuam os limites da 0.1.18: não dá para trocar o tipo de uma banda do ReaEQ, criar banda nem escolher preset pelo nome. Quem tem a 0.1.12 ou mais nova atualiza pelo botão **Atualizar** no plugin, com a transmissão parada: ele troca os arquivos sozinho e só pede para fechar e abrir a DAW. Quem tem uma versão mais antiga usa o instalador. **No Mac**, quem já está na 0.1.14 ou mais nova não precisa digitar a senha das Chaves. Esta beta passou nos testes automatizados no Windows e nos dois tipos de Mac, e o controle de plugins foi testado num REAPER real no Mac e num PC Windows real (instalação, desinstalação, mesa, ReaEQ, ReaComp e espectro); não houve teste num Mac Intel físico, em celular ou tablet reais, com interface ASIO nem com os plugins de terceiros reais. As betas são para testes e ainda não têm assinatura comercial.

## Instalar a beta no Mac

Esta beta usa assinatura local e ainda não foi notarizada pela Apple. O Mac pode avisar que não consegue verificar o instalador baixado pela internet.

Para testar o arquivo obtido nesta página, tente abri-lo; depois, em **Ajustes do Sistema → Privacidade e Segurança**, escolha **Abrir Mesmo Assim** e aprove esse instalador. [Procedimento oficial da Apple](https://support.apple.com/pt-br/102445). Se a mensagem indicar explicitamente malware detectado ou que o software danificará o computador, pare e informe o texto do alerta para investigação.

A instalação precisa da sua aprovação. A beta não desativa as proteções do Mac.
