# LUABRUTAL

Assistente generativo Luau que roda no navegador com WebLLM e WebGPU. Não usa
uma API de inferência: as conversas são processadas no dispositivo de cada
visitante.

## Usar

Abra o site publicado em Chrome ou Edge com suporte a WebGPU e selecione
**Ativar IA local**. O primeiro uso baixa o motor e os pesos do modelo de
repositórios externos e pode levar alguns minutos. É necessária conexão com a
internet para esse download. Escolha um modelo compatível com a memória do
dispositivo em Configurações.

Materiais TXT, Markdown e HTML podem ser importados ou colados em Configurações.
Eles e o histórico são guardados no navegador local e usados como contexto;
não são compartilhados entre visitantes nem enviados para treinar o modelo.
Adicionar materiais não retreina o modelo. O site não faz busca automática na
internet.

## Publicação

O GitHub Pages publica automaticamente os arquivos estáticos deste repositório
quando há um push para `main`.

## Limitações

Este é um projeto experimental e não é equivalente ao ChatGPT. Geração local
depende de navegador compatível com WebGPU, memória disponível e conexão para
baixar os componentes do modelo na primeira execução. Alguns dispositivos
móveis, computadores ou navegadores podem não conseguir executá-lo.
