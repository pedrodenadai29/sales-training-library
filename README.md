# Guia Rápido de Treinamento Comercial

**Classificação:** biblioteca interna de treinamento · **Visibilidade:** pública · **Branch principal:** `main`

## Visão geral

Biblioteca web local para consulta de treinamentos comerciais sobre peças e serviços, organizada por temas, subtemas e conteúdos em vídeo.

## Funcionalidades

- Navegação por temas e subtemas e pesquisa de conteúdo.
- Exibição de vídeos e materiais de apoio.
- Interface responsiva e tema claro/escuro.
- Administração local para criar, editar e excluir temas, subtemas e vídeos.
- Seleção de pasta local para gravar o catálogo e os arquivos de vídeo.
- Sessão administrativa com expiração por inatividade e verificação de senha derivada por hash.

## Tecnologias e arquitetura

Aplicação estática autocontida em HTML, CSS e JavaScript. Catálogo e lógica administrativa são incorporados em `treinamento.html`. A administração utiliza a File System Access API; preferências e estado de sessão ficam no navegador. Não foi identificado backend ou banco remoto nesta baseline.

## Requisitos e execução

Abra `treinamento.html` em navegador moderno. Para administração e seleção de pasta, utilize Chrome ou Edge em contexto seguro (`localhost` ou HTTPS). Alternativamente:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000/treinamento.html`.

## Conteúdo e assets

O catálogo inicial contém um tema, um subtema e um vídeo cadastrado. Outros vídeos preservados em `arquivos/videos/` podem não estar referenciados no catálogo. O arquivo `arquivos/videos/aplicacao-de-desconto.mp4` excede 100 MB e permanece no Google Drive, conforme `docs/ASSETS_EXTERNOS.md`; para versioná-lo no GitHub, é necessário Git LFS e envio por cliente Git compatível.

## Dados, segurança e limitações

O repositório é público. Publique somente vídeos e materiais cuja divulgação externa tenha sido autorizada; conteúdos corporativos restritos devem permanecer fora do Git. A permissão de pasta é concedida pelo navegador e não representa autorização corporativa multiusuário. A senha administrativa é verificada no cliente; não equivale a autenticação server-side. Não utilize como sistema compartilhado de gestão de conteúdo sem backend e controle de acesso no servidor.

## Testes e documentação

Consulte `PROJECT_CONTEXT.md`, `CHANGELOG.md` e `docs/ASSETS_EXTERNOS.md`. A publicação não representa homologação em todos os navegadores ou dispositivos.

## Estrutura principal

- `treinamento.html`: aplicação, catálogo e lógica administrativa.
- `arquivos/videos/`: vídeos associados ou preservados da origem.
- `docs/`: documentação de assets externos.
