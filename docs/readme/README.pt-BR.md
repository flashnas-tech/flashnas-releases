<p align="center"><a href="https://flashnas.tech/pt-BR/#overview"><img src="https://flashnas.tech/media/product/banner.png" alt="FlashNAS — Small on purpose. Fast by design." width="100%"></a></p>

<p align="center"><a href="https://flashnas.tech/pt-BR/#overview">▶ Assista à apresentação do FlashNAS (1:30)</a></p>

<h1 align="center">FlashNAS Releases</h1>

O FlashNAS é um software de NAS doméstico. Instale-o no computador e escolha uma pasta no disco. Assim, toda a família pode fazer backup de fotos e vídeos do iPhone ou Android pelo Wi-Fi de casa. Não é preciso comprar um NAS dedicado nem criar uma conta na nuvem.

<p align="center"><strong><a href="https://github.com/flashnas-tech/flashnas-releases/releases">Releases</a></strong> &nbsp;·&nbsp; <a href="https://flashnas.tech/pt-BR/#walkthrough">Guias ilustrados</a> &nbsp;·&nbsp; <a href="#development">Compilação rápida</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/pt-BR/">Site</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE">Mobile · AGPLv3</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md">Componentes de terceiros</a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <strong>Português (Brasil)</strong> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

> **[Compilar o FlashNAS a partir do código-fonte](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)**
>
> FlashNAS Mobile · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Licença comercial](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)

<p align="center"><a href="#first-photo">Sua primeira foto no disco</a> · <a href="#features">Recursos</a> · <a href="#install">Instalação e atualizações</a> · <a href="#map">Mapa do repositório</a> · <a href="#community">Comunidade e sugestões</a></p>

<a name="first-photo"></a>

## Onde fica a primeira foto?

1. **Instale no computador** No Windows, escolha x64. No Mac com chip da Apple, abra o DMG e arraste o app para Aplicativos. Para um sistema novo, escolha uma pasta de sistema vazia e aguarde o serviço iniciar. O destino das fotos é escolhido depois no celular.
2. **Escaneie o código certo** Sem o app, escolha “QR de download” no Mac e use a câmera do celular. Após a instalação, conecte os dois à mesma rede. Escolha “Código de conexão” no Mac e leia esse código em “Escanear código QR” no FlashNAS APP. Crie a primeira conta de administrador e a pasta pessoal ou entre com sua conta.
3. **Faça backup de um álbum** Em “Eu → Backup de álbum”, permita o acesso às fotos, escolha álbuns e destino e toque em “Fazer cópia agora”. Depois, abra o original no Finder ou Explorador de Arquivos.

<p align="center"><a href="https://flashnas.tech/media/product/finder.webp"><img src="https://flashnas.tech/media/product/finder.webp" alt="IMG_0428.jpg e detalhes do arquivo no Finder." width="100%"></a></p>

> **E se eu apagar uma foto no iPhone?**
>
> Após o backup, apagar a foto do álbum do iPhone mantém a cópia na pasta de backup do NAS.

[Ver o destino das fotos](https://flashnas.tech/pt-BR/#get-photo) · [Configurar o NAS](https://flashnas.tech/help/server-desktop/pt-BR/) · [Guia do celular](https://flashnas.tech/help/mobile-client/pt-BR/)

<a name="features"></a>

## Recursos

**Small on purpose. Fast by design.** Guarde os arquivos no computador de casa e gerencie tudo pelo app para celular, sem anúncios. A versão web está em desenvolvimento. Os arquivos ficam no seu disco. Como o FlashNAS não mantém armazenamento em nuvem nem serviço de retransmissão de arquivos, não há assinatura.

✓ Compatível · △ Com condições · [Recursos e downloads](https://flashnas.tech/pt-BR/download/#features)

| Recursos do servidor NAS | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| Servidor NAS | ✓ | ✓ | ✓ |
| Receber backups de fotos e vídeos | ✓ | ✓ | ✓ |
| Armazenar álbuns e arquivos | ✓ | ✓ | ✓ |
| Indexar o conteúdo de documentos | ✓ | ✓ | ✓ |
| Sincronizar arquivos | ✓ | ✓ | ✓ |
| Vários usuários e compartilhamento em família | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Executar downloads remotos | ✓ | ✓ | ✓ |
| Vídeo ao vivo e gravação | ✓ | ✓ | ✓ |
| Acesso remoto / P2P direto | △ | △ | △ |

| Recursos do app | Android | iOS |
| --- | :---: | :---: |
| Backup automático de fotos e vídeos | ✓ | △ |
| Gerenciar álbuns | ✓ | ✓ |
| Velocidade de reprodução e compatibilidade de vídeo | ✓ | ✓ |
| Gerenciar arquivos | ✓ | ✓ |
| Busca no conteúdo dos documentos | ✓ | ✓ |
| Consulta offline | ✓ | ✓ |
| Sincronizar arquivos | ✓ | △ |
| Vários usuários e compartilhamento em família | ✓ | ✓ |
| Alternar entre vários NAS e contas | ✓ | ✓ |
| Iniciar downloads no NAS | ✓ | ✓ |
| Ver câmeras ao vivo e assistir a gravações | ✓ | ✓ |
| Acesso remoto / P2P direto | △ | △ |

**Fotos e vídeos prontos para reproduzir** Veja as Motion Photos do Android no iPhone e as Live Photos do iPhone no Android. Escolha a velocidade de reprodução. O FlashNAS adapta os vídeos ao aparelho para uma reprodução mais fluida. Com um toque, transforme a pasta aberta em álbum.

**△ Backup e sincronização no iPhone** O iOS define quando executar backups em segundo plano. A sincronização de arquivos pausa em segundo plano e continua ao reabrir o app. Nas duas plataformas, permita a leitura e a gravação nas pastas que deseja sincronizar.

**△ Compartilhamento de arquivos do Windows** Se o compartilhamento do Windows usar a porta 445, o SMB do FlashNAS ficará indisponível. O WebDAV continuará funcionando.

<a name="remote"></a>

### △ Acesso remoto · Aplicativo oficial

O app tenta a rede local primeiro e depois o Tailcat, se estiver ativo. O Tailcat prioriza o P2P direto e pode retransmitir o tráfego criptografado por um servidor DERP público. Se necessário, o app muda automaticamente para outras conexões configuradas. Mantenha o NAS online. Depois que um administrador ativar o P2P, entre uma vez pelo Wi-Fi de casa ou importe um código de conexão completo de uma fonte confiável. Para IPv6 direto, as duas redes precisam se comunicar.

**Outras conexões** Escolha ZeroNews, ngrok ou Cloudflare Tunnel. O plano grátis do ngrok inclui 1 GB de tráfego de saída por mês. O Cloudflare Tunnel exige um domínio gerenciado por você na Cloudflare. Use sua própria conta ou token. Valem as condições e tarifas do provedor.

[Tailcat](https://github.com/tailscale/tailcat) · [ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) · [ngrok](https://ngrok.com/docs/pricing-limits/free-plan-limits/) · [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/)

### Vários dispositivos e consulta offline

Conecte vários NAS e alterne entre as contas de cada um. Offline, veja as prévias armazenadas em cache no celular para a conta ativa. Baixe os originais com antecedência.

**Busca em documentos** Pesquise em DOCX, XLSX, PPTX, TXT e PDFs sem criptografia com texto selecionável.

**Compartilhamento e sincronização** Dê à família acesso às pastas compartilhadas pelas contas do NAS. O FlashNAS não cria links públicos nem mantém um histórico de versões. A sincronização funciona entre o celular e o NAS. No momento, não há sincronização direta entre dois NAS.

**Escolha uma pasta no celular e outra no NAS. Alterações e exclusões são sincronizadas nos dois sentidos.**

<details>
<summary><strong>Local das fotos · Condição do backup</strong></summary>

- **E a próxima foto?** Ative “Cópia automática”. As fotos são enviadas quando o celular permite a execução do app e as condições de Wi-Fi ou carga são atendidas. O computador desligado ou em repouso não recebe arquivos.
- Na página, veja concluído e total, ou clique no canto superior direito em "Registro de cópias" para ver tarefas específicas. Para pausar, clique em "Pausar", depois clique em "Retomar".

<p align="center"><a href="https://flashnas.tech/media/product/ios-backup.webp"><img src="https://flashnas.tech/media/product/ios-backup.webp" alt="Destino do backup · Em inglês" width="44%"></a> &nbsp; <a href="https://flashnas.tech/media/product/android-backup.webp"><img src="https://flashnas.tech/media/product/android-backup.webp" alt="Álbuns e Wi-Fi · Em chinês" width="44%"></a></p>

Destino do backup · Em inglês · Álbuns e Wi-Fi · Em chinês

</details>

<details>
<summary><strong>Compartilhamento e transferência de arquivos</strong></summary>

- Abra a pasta de destino. Escolha o arquivo em “Arquivos → Adicionar → Enviar arquivo”. Confira o histórico e abra o arquivo no destino.
- Baixar para o celular: pressione e segure um arquivo na lista de arquivos para entrar no modo de seleção, marque os arquivos necessários e clique em "Baixar". Após o download no Android, você pode encontrá-lo na pasta "Baixar" do gerenciador de arquivos do celular; quando o sistema solicitar a escolha do local de salvamento, siga as instruções.
- Clique no ícone de transferência no topo da página de arquivos, ou abra "Eu → Registros de tarefa" para visualizar o progresso e o resultado de cada arquivo. Tarefas pausadas podem ser retomadas e tarefas falhadas podem ser tentadas novamente.

</details>

<details>
<summary><strong>Compartilhamento SMB · WebDAV</strong></summary>

1. No compartilhamento de rede, confira se o SMB está ativo. Anote o endereço do computador e o nome do compartilhamento.
2. No Mac, pressione ⌘K no Finder e digite o endereço SMB. No Windows, digite o caminho na barra de endereços do Explorador de Arquivos.
3. Entre com sua conta do NAS. Cada pessoa acessa os arquivos conforme suas permissões.

Abra 'Mais → Compartilhamento de rede' no aplicativo móvel, localize WebDAV e copie o endereço completo. Certifique-se primeiro que o celular, o computador que acessará os arquivos e o NAS estejam conectados à mesma rede doméstica.

</details>

<details>
<summary><strong>Downloads remotos</strong></summary>

- Adicione o link nos downloads remotos do celular.
- Escolha o destino e envie. Quando o NAS aceitar a tarefa, você pode fechar o app. Mantenha o computador conectado.
- Confira o progresso, pause ou retome a tarefa e abra o arquivo pronto no destino.

<p align="center"><a href="https://flashnas.tech/media/product/download-ui.webp"><img src="https://flashnas.tech/media/product/download-ui.webp" alt="Downloads remotos" width="60%"></a></p>

</details>

### Câmeras

Assista ao vivo e veja gravações com som se a câmera enviar uma faixa de áudio compatível. Grave sem parar ou defina uma programação semanal para salvar em uma pasta do NAS. Configure o prazo de retenção e o limite de espaço de cada câmera. A taxa de bits e o espaço livre também afetam a duração. O app não oferece áudio bidirecional, controle PTZ nem alertas de movimento.

[Guia de conexão de câmeras](https://flashnas.tech/pt-BR/camera-compatibility/)

<details>
<summary><strong>Câmeras</strong></summary>

- No celular, selecione câmera, data e hora. O espaço livre e a taxa de bits influenciam o tempo de retenção.
- Deixe as gravações da entrada em um álbum separado, fora da lista de todas as fotos.

<p align="center"><a href="https://flashnas.tech/media/product/nvr-ui.webp"><img src="https://flashnas.tech/media/product/nvr-ui.webp" alt="Câmeras" width="60%"></a></p>

</details>

<details>
<summary><strong>Conexões e contas</strong></summary>

- Copie o link de conexão no computador ou obtenha-o de alguém de confiança. Escolha Colar na tela de conexão do telefone e verifique o dispositivo exibido.
- Faça login com sua conta para esse NAS. Se a identidade do dispositivo não corresponder, pare e verifique com o proprietário. Não insira sua senha em um dispositivo desconhecido.

</details>

<a name="privacy"></a>

## Segurança e privacidade

Basta usar a conta do NAS, sem precisar de uma conta na nuvem do FlashNAS. O suporte só recebe os registros de diagnóstico se você os enviar.

- Após a configuração, mesmo sem internet ou se o site do FlashNAS sair do ar, você pode fazer backup e abrir arquivos se os aparelhos conseguirem se comunicar na rede local.
- Antes de liberar espaço, abra o original no computador. O backup mantém as fotos no celular. Guarde outra cópia do que for importante.

[Privacidade](https://flashnas.tech/pt-BR/privacy/) · [Termos](https://flashnas.tech/pt-BR/terms/)

<a name="install"></a>

## Instalação e atualizações

O instalador do servidor tem cerca de 16–32 MB para Windows x64, Mac com chip da Apple ou dispositivos compatíveis com Debian 13 ARM64. O app tem cerca de 30 MB. Os componentes necessários são baixados na instalação e os opcionais, conforme o uso. Mantenha o computador ligado, sem entrar em suspensão e com espaço para backups e gravações.

### Verificação de atualizações

As atualizações do Android exigem uma assinatura compatível. Para proteger seus dados, teste a compilação em um dispositivo sem o FlashNAS instalado.

- **Servidor NAS** Abra 'Mais → Atualizações' no computador, aguarde a verificação ser concluída. A página listará a versão instalada e as versões atualizáveis. Quando necessário, aguarde primeiro que as tarefas de envio ou backup no celular estejam concluídas, clique em 'Atualizar e reiniciar'. A página mostrará o progresso de download e instalação.
- **Android APK** No celular, abra "Eu → Configurações → Sobre" e clique em "Verificar atualizações". Ao encontrar uma nova versão, consulte a versão e as informações de atualização, clique em "Baixar atualização". Aguarde o download ser concluído.
- Se a verificação falhar, interrompa a instalação. Se instalou pela loja ou pelo TestFlight, atualize pelo mesmo canal.

<a name="cost"></a>

### Servidor NAS · 30 dias grátis · Compra única

O teste começa quando o administrador conclui a configuração. Não há pagamento antecipado nem cobrança automática. Ao fim do teste, sem licença, você ainda pode ver, baixar e exportar os arquivos a que tem acesso. Envios, edições e novos backups ficam limitados.

Cada licença vale para um NAS por vez. Você pode continuar usando a versão que comprou pelo tempo que quiser. Seu NAS verifica o certificado offline. Se perder o certificado, você pode recuperá-lo por e-mail.

[Preços e teste grátis](https://flashnas.tech/pt-BR/pricing/) · [Termos](https://flashnas.tech/pt-BR/terms/)

<a name="why"></a>

## Por que criamos o FlashNAS

Criamos o FlashNAS para aproveitar o computador e os discos que já tínhamos em casa.

Nossos discos ainda tinham espaço para fotos, documentos e gravações.

Instale o aplicativo e escolha uma pasta. Use o computador normalmente, sem formatar o disco, trocar de sistema ou configurar contêineres.

<p align="center"><a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d"><img src="https://flashnas.tech/media/crew/first-light.webp" alt="Ver o vídeo" width="52%"></a><br>
<a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d">Ver o vídeo</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/pt-BR/#walkthrough">Guias ilustrados · 6</a></p>

<a name="compare"></a>

## Onde guardar os arquivos da família?

|  | NAS dedicado | Disco na nuvem | FlashNAS |
| --- | --- | --- | --- |
| Equipamento | Gabinete e discos separados | Espaço do provedor | Seu computador e seu disco |
| Configuração | Configurar o aparelho | Entrar no serviço | Instalar o aplicativo e escolher uma pasta |
| Local dos arquivos | Discos do NAS | Servidores do provedor | Pasta no seu disco |
| Custos recorrentes | Energia, discos e opcionais | Conforme o plano | Energia e discos, sem assinatura do FlashNAS |

O FlashNAS cuida do armazenamento diário. Continue usando suas ferramentas para gerenciar máquinas virtuais, contêineres e RAID.

<a name="community"></a>

## Comunidade e sugestões

No celular, abra “Eu → Fale conosco”. Informe o horário, o que você fez e a mensagem exibida. Por exemplo, indique em qual foto o backup parou.

Não publique códigos de conexão, logs brutos ou fotos pessoais. Informe problemas de segurança em particular pelo site.

[Relatar problema de segurança](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)

<p><a href="https://flashnas.tech/pt-BR/support/">Suporte</a> &nbsp;·&nbsp; <a href="https://www.reddit.com/user/FlashNAS/">Reddit</a> &nbsp;·&nbsp; <a href="https://www.youtube.com/@FlashNAS">YouTube</a> &nbsp;·&nbsp; <a href="https://x.com/FlashNASTech">X</a></p>

<a name="partners"></a>

### Parcerias e componentes de terceiros

Mídia (FFmpeg) · Sincronização (Syncthing) · Downloads (Gopeed) · Câmeras (go2rtc)

[Suporte](https://flashnas.tech/pt-BR/support/) · [Código aberto](https://flashnas.tech/pt-BR/licenses/) · [Componentes de terceiros](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md)

<a name="development"></a>

## Compilar o FlashNAS a partir do código-fonte

[FlashNAS Mobile · Android / iOS](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)

<a name="map"></a>

## Mapa do repositório

[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases) · [FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile/blob/main/README.md)

<a name="license"></a>

## FlashNAS Mobile · License · Licença

**Código do FlashNAS** [GNU Affero General Public License v3.0 (AGPL-3.0-only)](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE)

Você pode usar, modificar e distribuir o código próprio do FlashNAS Mobile, inclusive para fins comerciais. Ao distribuir, forneça o código-fonte correspondente conforme a licença. Se a versão modificada permitir interação em rede, ofereça em destaque acesso gratuito ao código-fonte correspondente a todos os usuários que interajam com ela remotamente.

**[Licença comercial](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)** A AGPL permite o uso comercial. Fale conosco se precisar de outras condições para integração em produtos de código fechado, pré-instalação ou distribuição OEM.

**[Política da marca](https://github.com/flashnas-tech/flashnas-mobile/blob/main/TRADEMARK.md)** O uso do nome e do logotipo do FlashNAS segue a política de marca. Componentes de terceiros têm licenças próprias.

[Licença do código-fonte](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Componentes de terceiros](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md) · [Como contribuir](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CONTRIBUTING.md) · [Acordo de contribuição](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CLA.md) · [Relatar problema de segurança](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)
