# SIP Agent Booster

Extensão para Chrome e Edge que melhora o softphone do agente no Native Infinity (ETECC): indicador de qualidade da chamada, alertas, atalhos de teclado, mini-telefone flutuante e visual renovado.

**Versão atual: 0.8.1**

## Baixar

[**⬇ Baixar SIP-Agent-Booster.zip**](https://github.com/ChromeExtensionsETECC/Native_Sip_Extensions/raw/main/SIP-Agent-Booster.zip)

## Instalar (2 minutos)

1. **Extraia o ZIP** numa pasta que você não vai apagar, por exemplo `C:\Extensoes\SIP-Agent-Booster`. O navegador lê a extensão dessa pasta, então não apague nem mova depois.
2. Abra `chrome://extensions` (no Edge: `edge://extensions`) e ligue o **Modo do desenvolvedor**.
3. Clique em **Carregar sem compactação** e escolha a pasta extraída (a que tem o `manifest.json`).
4. Recarregue a página do agente (F5) e faça login normalmente.

> Se o Chrome mostrar "Desative as extensões do modo de desenvolvedor", clique em **Cancelar**. É normal nesse tipo de instalação.

Requisitos: Chrome ou Edge **116 ou mais novo** (o mini-telefone depende disso).

## Atualizar

1. Feche a página do agente.
2. Baixe o ZIP novo e extraia **na mesma pasta**, substituindo os arquivos.
3. Em `chrome://extensions`, clique no botão de recarregar (seta circular) no cartão da extensão e dê F5 na página do agente.

As novidades de cada versão aparecem na lateral da tela de login do Native.

## Como usar

- **Indicador de qualidade** (canto inferior direito): RTT, jitter, perda e nota da chamada. Verde é boa, amarelo regular, vermelho ruim.
- **Mini-telefone flutuante:** clique em **⧉** no indicador ou aperte **Alt+P**. Disca, atende, desliga, muta, transfere e pausa (Banheiro ou Pausa para Café; os demais motivos ficam na tela do ramal). Mantenha a guia do agente aberta.
- **Atalhos** (na página do agente): Alt+P mini-telefone · Alt+A atender · Alt+H desligar · Alt+M mutar · Alt+D campo de discagem · Alt+Enter ligar.
- **Configurações:** clique no ícone da extensão para ligar ou desligar recursos, trocar os atalhos, escolher teclado **quadrado ou redondo** e ajustar os alertas.
- **Atendimento automático:** vem desligado; se ativado, atende a chamada que tocar por 10 segundos (ajustável).

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| Não aparece o indicador | Recarregue a página (F5) e confirme que a extensão está ligada em `chrome://extensions`. |
| O ⧉ diz que o mini-telefone está indisponível | Atualize o navegador (versão 116 ou mais nova). |
| Não aparecem notificações | Libere as notificações do Chrome no Windows (Configurações, Sistema, Notificações). |
| A janela flutuante some | A guia do agente foi fechada ou recarregada. Abra de novo com Alt+P. |
| Parou de funcionar depois de uma atualização do Native | Avise o responsável pela extensão, informando o que falhou. |

Para desinstalar, clique em **Remover** no cartão da extensão em `chrome://extensions`.

A extensão funciona só em `eteccnet.native-infinity.com.br` e não envia nenhum dado para fora.
