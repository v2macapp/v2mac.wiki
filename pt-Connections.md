# Ligações

Abra a janela **Ligações** através do segundo botão de vidro no fundo da barra lateral. Apresenta em tempo real todos os pedidos que passam pelo núcleo.

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/connections.png" alt="Janela Ligações" width="720"></p>

## Colunas

Aplicação (ícone e nome) · destino `host:port` · tempo em aberto (ponto verde) ou duração · rota (**Proxy**, **Direto**, **Bloquear** ou **Via** a roxo com a bandeira do servidor; passe o cursor para ver o nome), com a regra responsável ou «Sem regra · <modo>» · bytes enviados e recebidos. Clique numa coluna para ordenar.

## Ferramentas

- **Agrupar por** (no menu de filtros, abaixo do filtro de rota): Sem agrupamento, Por destino ou Por aplicação. Os domínios relacionados e as aplicações do mesmo fornecedor partilham uma linha; os grupos mostram contagens e tráfego total.
- **Filtro:** Todas / Abertas e Todas / Proxy / Direto / Bloquear / Via; pesquisa de aplicações e destinos.
- **Cores:** **Definição de proxy da aplicação** a laranja para aplicações configuradas individualmente para usar a porta do V2Mac; **Alternativa da configuração** a roxo para tráfego encaminhado pelas regras de uma configuração importada.
- **Registo de eventos** no fundo: cada ligação quando abre e fecha.
- **Clique direito** numa ligação: abrir a aplicação ou mostrá-la no Finder (ou o ficheiro exato de uma ferramenta de linha de comandos); abrir o site no navegador (portas web); adicionar a aplicação ou o destino a uma regra (**Adicionar aplicação à regra**, **Adicionar destino à regra**); **Mostrar regra** abre a regra responsável na janela Regras.
  - **Detalhes** apresenta todas as informações conhecidas (endereço IP, horas de abertura e fecho, bytes, rota e regra, entrada e saída, porta de origem, processo, PID, caminhos); selecionar uma linha copia-a.
  - **Copiar** copia o destino, nome do destino, endereço IP, caminhos, PID ou todos os detalhes como texto. Com várias linhas selecionadas, copia os destinos ou detalhes.
- **Limpar** remove as linhas de ligações fechadas e o registo.

## Notas

- As ligações só são registadas enquanto esta janela ou a janela Regras estiver aberta.
- Os nomes das aplicações vêm de `nettop` e não exigem permissões adicionais. Ligações muito curtas podem fechar antes da identificação e aparecer sem aplicação.
- No modo TUN, o V2Mac identifica a ligação da aplicação através do túnel, pelo que a maioria das linhas continua a mostrar a aplicação.
- São mantidas, no máximo, 1 000 linhas e 2 000 linhas de registo.
