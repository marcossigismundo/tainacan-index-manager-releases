# Tainacan Index Manager

Plugin para WordPress que deixa o [Tainacan](https://tainacan.org/) mais rápido em acervos grandes. Ele copia os itens para um índice no Elasticsearch ou OpenSearch e responde por ali as listagens, os filtros e as buscas. Quando o índice não consegue dar a resposta, o banco de dados responde, como no Tainacan sem o plugin.

**[Baixar a versão mais recente](https://github.com/marcossigismundo/tainacan-index-manager-releases/releases)**

Este repositório guarda só os pacotes para instalação.

## O que ele faz

- Responde pelo índice as listagens de coleção, os filtros e a busca por texto.
- Mostra no painel um semáforo com o estado do Elasticsearch, da fila de indexação e da cobertura do acervo.
- Permite ensinar à busca sinônimos, grafias antigas e correções, sem reindexar.
- Pode tolerar erros de digitação na busca (opcional).
- Avisa por e-mail quando algo para de funcionar (opcional).

## Requisitos

- WordPress 6.0 ou mais novo e PHP 7.4 ou mais novo, de preferência com a extensão `intl`
- Plugin Tainacan ativo
- Um servidor Elasticsearch 7 ou 8, ou OpenSearch 1 ou 2, acessível pelo servidor do site

A versão 1.6.0 foi testada com WordPress 6.9, Tainacan 1.4.1, PHP 8.2 e Elasticsearch 8.6. Ela ainda não foi testada com OpenSearch.

## Instalação

1. Em [Releases](https://github.com/marcossigismundo/tainacan-index-manager-releases/releases), baixe o arquivo `tainacan-index-manager-X.Y.Z.zip`. Os arquivos "Source code" não contêm o plugin.
2. No WordPress, abra **Plugins > Adicionar plugin > Enviar plugin**, escolha o zip e ative.
3. Em **Tainacan > Outros > Configurações da Indexação**, informe o endereço e a credencial do Elasticsearch.
4. Clique em **Testar conexão** e depois em **Criar índice**. Todos os itens entram na fila.
5. Nas configurações, marque **Habilitar processamento automático de lotes** e salve. Acompanhe em **Tainacan > Outros > Gestão da Indexação**. Até a fila terminar, o banco de dados continua respondendo.

## Atualização

O plugin não se atualiza sozinho. Baixe o zip novo e envie pelo mesmo caminho da instalação: o WordPress oferece substituir a versão atual, e as configurações e o índice são mantidos. Faça um backup antes.

## Dados enviados

O plugin envia o conteúdo dos itens (títulos, descrições, metadados e termos) e os textos buscados apenas para o servidor de Elasticsearch ou OpenSearch que você configurar. Proteja esse servidor com senha e não o deixe aberto na internet.

## Problemas e sugestões

Abra uma [issue](https://github.com/marcossigismundo/tainacan-index-manager-releases/issues) com as versões do WordPress, do Tainacan, do plugin e do Elasticsearch. As issues são públicas: não inclua senhas nem endereços internos.

## Licença

[GPL, versão 2 ou posterior](LICENSE). O pacote inclui o [Vue.js](https://vuejs.org/), sob licença MIT.
