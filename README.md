# CelCam Pro

![Versão](https://img.shields.io/badge/vers%C3%A3o-v1.2.0-2ea44f)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D4?logo=windows&logoColor=white)

**CelCam Pro** transforma o celular Android em uma webcam profissional para o PC. O app Android captura o vídeo com Camera2 direto, codifica em H.264 de baixa latência e transmite por USB (ADB) ou Wi-Fi para o aplicativo Desktop, que exibe o preview, controla a câmera remotamente e entrega o vídeo como webcam virtual para Zoom, Teams, OBS, Meet e similares.

## Download (v1.2.0)

Página da versão mais recente: [releases/latest](https://github.com/giulianolagni/celcam-pro-releases/releases/latest)

| Arquivo | Plataforma | Link direto |
|---|---|---|
| `CelCamPro-v1.2.0-android.apk` | Android 8.0+ | [Baixar](https://github.com/giulianolagni/celcam-pro-releases/releases/download/v1.2.0/CelCamPro-v1.2.0-android.apk) |
| `CelCamPro-v1.2.0-windows-x64.zip` | Windows 10/11 (64 bits) | [Baixar](https://github.com/giulianolagni/celcam-pro-releases/releases/download/v1.2.0/CelCamPro-v1.2.0-windows-x64.zip) |
| `SHA256SUMS.txt` | Verificação de integridade | [Baixar](https://github.com/giulianolagni/celcam-pro-releases/releases/download/v1.2.0/SHA256SUMS.txt) |

## Novidades da v1.2.0

- **Controle de exposição (EV):** compensação de exposição ajustável, sincronizada entre celular e PC.
- **Sem rolagem acidental:** a roda do mouse não altera mais combos e sliders.
- **Tela preta "Sem sinal"** na webcam virtual quando o celular desconecta.
- **Bandeja do sistema:** minimizar mantém o stream ativo; fechar no X encerra o app de vez.

- **Atualização automática direta:** Android e Windows verificam o GitHub Releases, baixam a nova versão, validam o SHA-256 e aplicam com um toque.
- **Webcam virtual em 1 clique (Windows):** o UnityCapture vem embutido; o aplicativo registra o driver (pede permissão de administrador uma vez) sem instalar nada manualmente.
- **Preview do Android** corrigido com o aparelho na horizontal.

## Principais recursos

- **Todas as lentes do celular:** traseiras Ultra-Wide, Principal e Telefoto, e frontal em dois perfis (Aberta e Fechada), sincronizadas entre celular e PC.
- **Vídeo H.264 de baixa latência** (Annex-B) em até 4K/60 FPS, conforme o suporte do aparelho.
- **Flash com força ajustável** (lanterna com níveis de intensidade no Android 15+ e fallback seguro em versões anteriores), controlado por slider no PC.
- **Ring Light frontal** usando a tela do celular, com temperatura de cor e brilho ajustáveis.
- **Dim Screen OLED:** tela preta com brilho mínimo, mantendo a câmera ativa. Ligar o Ring Light desliga o Dim Screen automaticamente.
- **Foco por toque ou clique** (celular ou PC), com **trava de AF/AE** e retorno ao foco contínuo.
- **Grade de composição** apenas visual no preview (nunca é enviada na webcam virtual).
- **Webcam virtual** no PC (UnityCapture/OBS), com aviso amigável caso nenhum driver esteja instalado; o preview e os controles continuam funcionando.
- **Telemetria em tempo real:** FPS, latência, bitrate, resolução, conexão, bateria e temperatura.

## Instalação e uso rápido

### Android (APK)
1. Baixe `CelCamPro-v1.2.0-android.apk` e copie para o celular (ou baixe direto nele).
2. Permita a instalação de apps de fontes desconhecidas para o navegador ou gerenciador de arquivos usado.
3. Abra o app, conceda as permissões de câmera e notificações e inicie a transmissão.

### Windows (ZIP)
1. Baixe `CelCamPro-v1.2.0-windows-x64.zip` e extraia em uma pasta de sua escolha.
2. Execute `CelCamPro\CelCamPro.exe`. Não é necessário instalar Python.
3. Se o Windows SmartScreen avisar, escolha "Mais informações" e "Executar assim mesmo" (o aplicativo não possui assinatura de código paga).

### Webcam virtual
No Windows, use o botão de ativar a webcam virtual no aplicativo (1 clique; o UnityCapture vem embutido e o Windows pede permissão de administrador). Alternativas manuais:
- **OBS Studio** (Virtual Camera), ou
- **UnityCapture**, ou
- execute `instalar_webcam_win.ps1` (incluído na pasta `CelCamPro` do ZIP) em um PowerShell como administrador.

Depois, selecione a câmera virtual no aplicativo de videochamada. Sem driver, o CelCam Pro continua funcionando apenas com o preview.

### Conexão
- **USB (ADB):** ative a Depuração USB no celular, conecte o cabo e autorize o computador. O aplicativo Desktop executa o `adb forward` automaticamente; use o botão de conexão USB.
- **Wi-Fi (mDNS/IP manual):** celular e PC na mesma rede. O celular é descoberto automaticamente por mDNS; se não aparecer, informe o IP exibido no app Android e conecte manualmente.

## Atalhos de teclado no PC

| Tecla | Ação |
|---|---|
| `C` | Inverter câmera (traseira/frontal) |
| `M` | Alternar espelho horizontal |
| `G` | Mostrar/ocultar grade de composição |
| `D` | Ligar/desligar Dim Screen |

No preview, o **clique esquerdo** define o ponto de foco e o **clique direito** volta ao foco automático contínuo. O botão **Travar foco** do painel de controles trava AF/AE.

## Requisitos e solução de problemas

**Requisitos:** celular Android 8.0 (API 26) ou superior; PC com Windows 10/11 64 bits; cabo USB de dados ou Wi-Fi na mesma rede.

- **Firewall:** libere no Windows as portas TCP **5544** (vídeo) e **5545** (controle) para conexões por Wi-Fi.
- **USB não conecta:** confirme a Depuração USB ativa, autorize o computador no celular e teste com `adb devices` (o aparelho deve aparecer como `device`).
- **Câmera não aparece nos apps de videochamada:** instale OBS Virtual Camera ou UnityCapture e reinicie o aplicativo de videochamada.
- **Celular não é descoberto por Wi-Fi:** algumas redes bloqueiam mDNS; use o IP manual ou conecte por USB.

### Verificar integridade (SHA-256)

```powershell
Get-FileHash .\CelCamPro-v1.2.0-android.apk -Algorithm SHA256
Get-FileHash .\CelCamPro-v1.2.0-windows-x64.zip -Algorithm SHA256
```

Compare com o conteúdo de `SHA256SUMS.txt`:

| Arquivo | SHA-256 |
|---|---|
| `CelCamPro-v1.2.0-android.apk` | `a5663984e6dcb9bd46246046f3ad293152048711d4cf48b41dcf6f65a270f315` |
| `CelCamPro-v1.2.0-windows-x64.zip` | `b2fc256a4148f8c1a5ea6694b590c3acd363c460b7b89f11e452f129a586ba0f` |

O APK é assinado com certificado próprio (CN=CelCam Pro). SHA-256 do certificado: `a8d6e1e1147a8ad25c85ca8069dcefb880647e9a5aadeebf021f261a811a76bd`.
