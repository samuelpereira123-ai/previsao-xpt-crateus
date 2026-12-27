# PREVISÃO XPT CRATEÚS

Painel inicial para registrar snapshots do relatório Volume SOC destinados ao XPT_CE_Crateús (station 7734).

## Publicar com GitHub Pages
1. Abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/ (root)`, depois salve.
4. O endereço esperado será `https://samuelpereira123-ai.github.io/previsao-xpt-crateus/`.

## O que o protótipo faz
- Importa o JSON do relatório Volume SOC.
- Procura a base de destino cujo nome contém Crateús.
- Registra hora, pacotes, TOs, sacas e paletes.
- Exibe histórico e gráfico das capturas.
- Permite registrar o volume realmente recebido e exportar CSV.

## Limitações
- O histórico usa localStorage: fica somente neste navegador/dispositivo. Não é um banco compartilhado; limpar os dados do navegador pode apagá-lo.
- O volume SOC é o estoque observado naquele instante, não uma confirmação de chegada no dia seguinte.
- Ainda não há modelo preditivo validado. Ele será desenvolvido após acumular snapshots e volumes reais recebidos.
- Não coloque cookies, tokens, chaves ou credenciais da operação neste repositório público.

## Próximas etapas
1. Validar o JSON em diferentes dias e horários.
2. Configurar banco remoto seguro para histórico compartilhado.
3. Construir e validar modelo usando capturas e volumes efetivamente recebidos.
4. Investigar coleta automatizada apenas por endpoint autorizado, sem expor credenciais no frontend.
