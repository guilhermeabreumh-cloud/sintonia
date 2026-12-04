# Sintonia

Cliente IPTV para Windows 10/11 (x64): listas M3U (link ou arquivo) e login Xtream Codes, com player baseado no libVLC.

## Download e instalação

Na página de [Releases](../../releases/latest), baixe **`Sintonia-win-Setup.exe`** e execute. Ele instala
para o seu usuário (sem pedir administrador), cria os atalhos e abre o app. A partir daí o Sintonia
**se atualiza sozinho**: quando sair uma versão nova, aparece uma faixa "Atualizar e reiniciar".

Prefere sem instalar? Baixe `Sintonia-win-Portable.zip`, extraia e execute `Sintonia.exe` (também se atualiza).
Não precisa instalar .NET nem VLC.

## Primeiro uso

1. Aceite o aviso legal.
2. Clique em **Adicionar perfil** e escolha **Lista M3U (link)**, **Arquivo M3U** ou **Xtream Codes**.
3. Entre no perfil e escolha um canal.

Perfis, favoritos e configurações ficam em `%AppData%\Sintonia` (senhas criptografadas pelo Windows).

## Reprodução ao vivo

- Canais Xtream tocam por HLS primeiro, lidos pelo próprio app (lista sempre renovada, cada pedaço baixado uma vez, em ordem). Se o painel não oferecer HLS, o canal volta ao `.ts` e a escolha fica lembrada.
- No `.ts`, o app mantém a conexão, reconecta sozinho quando o servidor fecha e descarta o trecho que o servidor reenvia.
- Buffer configurável (Automático, Rápido, Estável, Máximo) e decodificação pela placa de vídeo com troca automática para CPU se falhar.

## Aviso

O Sintonia é só um reprodutor: não inclui canais, listas ou credenciais. Use apenas conteúdo que você tem direito de acessar.
O Windows pode avisar que o app é de um editor desconhecido (o executável não é assinado): clique em **Mais informações → Executar assim mesmo**.

## Avisos

O app lê o arquivo [`avisos.json`](avisos.json) deste repositório (ao abrir e a cada 30 min) para mostrar
recados e saber se há versão mínima. Nada do usuário é enviado; dá para desligar em Configurações → Privacidade.
