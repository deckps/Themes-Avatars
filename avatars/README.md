# Catálogo de avatares do Decks

Estrutura independente dos temas existentes. Não altera o formato .psavatar nem o motor de downloads.

## Manifesto

`catalog.json` é o ponto de entrada. A versão 1 contém `schema_version`, `catalog_version`, `updated_at`, `categories` e `avatars`. Incrementar catalog_version e atualizar a data ao publicar alterações.

Cada avatar deve ter:

- id: identificador estável e único.
- name: nome de exibição.
- category: ID de uma categoria do manifesto.
- image: caminho relativo ao manifesto, ou URL HTTPS autorizada, da imagem original.
- thumbnail: caminho relativo ao manifesto, ou URL HTTPS autorizada, da miniatura.
- width e height: dimensões reais em pixels da imagem original.
- source: URL ou identificação verificável da origem.
- license: licença ou autorização de redistribuição aplicável.
- sha256: hash SHA-256 (64 caracteres hexadecimais) da imagem original.

Guardar imagens próprias ou autorizadas em `images/` e miniaturas em `thumbnails/`. Usar miniaturas quadradas leves (WebP ou PNG, alvo de 128 × 128), sem ampliar artificialmente a imagem original. Não publicar arquivos sem direitos de distribuição.

## Integração proposta

O aplicativo consulta o manifesto por HTTPS e armazena a última versão válida em cache. Resolve caminhos relativos em relação à URL do manifesto. Carrega miniaturas sob demanda, baixa a imagem original ao selecionar e abre no editor de avatar existente para geração local de .psavatar. Não baixar o catálogo inteiro de imagens antecipadamente. Validar tamanho, tipo, dimensões e hash antes da conversão. Um manifesto inválido não deve substituir o cache válido.

O catálogo v2 contém 337 imagens PNG clássicas de 160 × 160, obtidas do pacote comunitário [PSN-Avatars de W-i-n-7](https://github.com/W-i-n-7/ps4-jb-avatars/releases/tag/1). A autorização de redistribuição foi informada pelo mantenedor do Decks, sem verificação independente dos direitos dos titulares. Os PNGs são preservados sem alterações e usados também como miniaturas; os nomes são identificadores de origem, não nomes oficiais verificados. Arquivos com códigos de produtos específicos e arquivos .xavatar não foram importados. A integração com o APK depende da implementação e validação do Claude Code. Nenhuma alteração no PKG é necessária apenas para consultar o catálogo.
