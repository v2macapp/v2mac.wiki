# Resolução de problemas e perguntas frequentes

## Resolução de problemas

**«Não é possível abrir o V2Mac» / «A Apple não conseguiu verificar…»**
O DMG não está notarizado. Clique em **Abrir mesmo assim** em Definições do sistema → Privacidade e segurança, execute `xattr -dr com.apple.quarantine /Applications/V2Mac.app` ou instale com Homebrew.

**Ligado, mas nada carrega («Sem resposta através deste servidor»)**
O núcleo está em execução, mas o servidor não encaminha tráfego. Teste a latência real do grupo (⌘T) e escolha um servidor que responda, ou ative a [seleção automática de servidor](pt-Connecting#seleção-automática-de-servidor). Consulte o painel de registo (⇧⌘L) para ver o erro do núcleo. Em redes filtradas, clique em **Encontrar definições…** na secção Fragmentação TLS de Definições → Ligação; para servidores atrás da Cloudflare, experimente [Encontrar IP limpo](pt-Servers-and-Subscriptions#encontrar-um-ip-cloudflare-limpo).

**«A porta 10808 está em uso»**
Outra aplicação ou cliente proxy está a usar a porta. A notificação oferece **Usar porta N**; também pode alterar a porta em Definições → Proxy.

**Um servidor falha com «unknown authority»**
Usa um certificado autoassinado. Ative **Permitir servidores inseguros** em Definições → Ligação apenas se confiar no servidor.

**O núcleo não inicia depois de adicionar uma regra**
Uma lista `geosite:` ou `geoip:` da regra não existe. O registo indica o nome. Remova ou corrija a regra; a janela Regras só apresenta listas existentes.

**As regras de aplicação não têm efeito**
No modo TUN, as aplicações não são identificadas; use regras de destino ou IP. Sem TUN, a aplicação tem de usar o proxy do sistema ou a porta do V2Mac. Com o Proxy do sistema desativado, as aplicações configuradas individualmente para usar a porta ignoram as regras.

**O navegador ignora as regras de destino**
Os navegadores usam QUIC (UDP 443), que oculta o nome do destino. Ative **Bloquear QUIC** na janela Regras.

**Sem Internet depois de o V2Mac sair ou falhar**
O bloqueio de emergência mantém o bloqueio até o V2Mac o levantar. Abra o V2Mac e clique em **Permitir tráfego**, ou reinicie o Mac.

**O ponto do proxy do sistema está vermelho**
Outra aplicação alterou as definições do proxy do sistema. Desative e volte a ativar **Proxy do sistema**.

**O TUN pede a palavra-passe sempre**
O V2Mac pede uma vez, para instalar o seu auxiliar. Se continuar a pedir sempre que abre, verifique se o V2Mac está permitido em **Definições do Sistema → Geral → Itens de início e extensões** e consulte Settings → General → Privileged helper. As versões sem certificado da Apple pedem sempre.

**Falha na atualização da subscrição**
Experimente a outra rota (**Atualizar via proxy** quando ligado). São suportadas subscrições Clash YAML e sing-box; se não aparecerem servidores, os respetivos tipos não são utilizáveis pelo V2Mac (TUIC, WireGuard).

**Comunicar um problema**
Definições → Acerca → **Comunicar um problema** cria um relatório com registos e detalhes de falhas recentes. São removidos nomes e endereços de servidores, ligações de subscrição, chaves, sites visitados e o nome da sua conta. Leia-o e elimine o que não quiser partilhar; depois escolha **Copiar e abrir GitHub** e cole-o no problema. O V2Mac não envia nada automaticamente.

## Perguntas frequentes

**O V2Mac é um cliente V2Ray para Mac?**
Sim. Executa Xray-core, o sucessor do núcleo V2Ray, e lê ligações e subscrições V2Ray e Xray.

**Suporta VLESS REALITY e XTLS Vision?**
Sim, através de ligações e no editor de servidores, com transportes TCP, WebSocket, gRPC, HTTPUpgrade, XHTTP e mKCP.

**Como encaminho todas as aplicações pelo proxy, incluindo as que não têm definições de proxy?**
Ative **TUN**.

**Posso usá-lo como alternativa ao Proxifier?**
Sim. Tem regras por aplicação e destino, importação Proxifier, Clash, sing-box, v2rayN e Shadowrocket, e Bloquear QUIC. Consulte [Encaminhamento](pt-Routing).

**Outros dispositivos da minha rede podem usá-lo?**
Sim: Definições → Proxy → **Permitir ligações da LAN**, de preferência com nome de utilizador e palavra-passe (só esses dispositivos precisam deles; as aplicações do Mac não). Configure o outro dispositivo com o endereço LAN e a porta do Mac.

**Funciona em Macs Intel ou versões anteriores do macOS?**
Não. Requer macOS 26 ou posterior em Apple Silicon.

**O V2Mac recolhe dados?**
Não. Consulte [Referência de definições](pt-Settings-Reference#privacidade).

**Como evito fugas WebRTC e DNS no Chrome?**
Use [noleaker](https://github.com/v2macapp/noleaker), uma extensão gratuita do mesmo autor, com o proxy `127.0.0.1:10808`.

**Onde são guardados os servidores e como os transfiro para outro Mac?**
Em `~/Library/Application Support/v2mac`. Use **Exportar cópia de segurança…** e **Restaurar cópia de segurança…**.
