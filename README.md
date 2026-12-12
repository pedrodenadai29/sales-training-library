# Guia Rápido de Treinamento Comercial

Biblioteca web local para consulta de treinamentos comerciais sobre peças e serviços, organizada por temas, subtemas e conteúdos em vídeo.

## Funcionalidades

- Navegação por temas e subtemas.
- Pesquisa de conteúdo.
- Exibição de vídeos e materiais de apoio.
- Interface responsiva para desktop e dispositivos móveis.
- Preferência de tema claro/escuro.
- Administração local do catálogo: criar, editar e excluir temas, subtemas e vídeos.
- Seleção de pasta local para gravar a biblioteca e seus arquivos de vídeo.
- Sessão administrativa com expiração por inatividade e verificação de senha derivada por hash.

## Conteúdo atual

A biblioteca recebida contém um tema, um subtema e um conteúdo de vídeo cadastrado: **Como aplicar descontos na ordem de vendas a nível de item e a nível de cabeçalho da ordem de venda**.

Os demais arquivos MP4 pequenos presentes na pasta de origem foram preservados no diretório `arquivos/videos/`, embora não estejam referenciados no catálogo atual.

## Executar

1. Baixe ou extraia o repositório completo.
2. Abra `treinamento.html` em um navegador moderno.
3. Para utilizar a administração e selecionar a pasta da biblioteca, use Google Chrome ou Microsoft Edge no computador, em contexto seguro (`localhost` ou HTTPS).

Para servir a pasta localmente:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000/treinamento.html`.

## Estrutura

- `treinamento.html`: aplicação, catálogo inicial, interface e lógica administrativa.
- `arquivos/videos/`: vídeos associados ou preservados da pasta de origem.
- `docs/ASSETS_EXTERNOS.md`: arquivo de vídeo maior que o limite de upload GitHub convencional.

## Arquitetura e limites

- Aplicação estática, sem backend ou banco de dados remoto identificado.
- Catálogo incorporado no HTML; alterações administrativas são gravadas na pasta local escolhida pelo usuário.
- Preferências e estado da sessão usam armazenamento do navegador.
- A permissão de acesso à pasta é concedida pelo navegador e não representa autorização corporativa multiusuário.
- A senha administrativa é verificada no cliente; isso não equivale a autenticação server-side. Não utilize a biblioteca como sistema seguro de gestão de conteúdo compartilhado sem backend e controle de acesso no servidor.

## Arquivo grande

`arquivos/videos/aplicacao-de-desconto.mp4` possui aproximadamente 118 MB e excede o limite de 100 MB por arquivo do GitHub. O original permanece no Google Drive e está referenciado em `docs/ASSETS_EXTERNOS.md`. Para armazená-lo diretamente no GitHub, será necessário configurar Git LFS e enviar o objeto LFS por um cliente Git compatível.

## Manutenção

Ao alterar o catálogo, preserve `library_id`, `schema_version`, validações e a estrutura de conteúdo. Consulte `PROJECT_CONTEXT.md` e `CHANGELOG.md`.
