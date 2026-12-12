# PROJECT_CONTEXT — Guia Rápido de Treinamento Comercial

## Baseline

- Fonte: pasta `facchini-treinamento-comercial` em PROJETOS DIGITAIS.
- Aplicação: `treinamento.html`.
- Formato do catálogo: `guia-comercial-consulta-v3`, schema version 5.
- Catálogo recebido: 1 tema, 1 subtema e 1 conteúdo de vídeo.
- Repositório: `pedrodenadai29/treinamento-comercial`.

## Finalidade

Disponibilizar uma biblioteca digital de treinamentos comerciais sobre peças e serviços, com navegação por temas/subtemas, pesquisa e reprodução de vídeos.

## Arquitetura

Aplicação estática em um HTML autocontido:
- Interface, estilos, ícones, scripts e catálogo JSON incorporados em `treinamento.html`.
- Preferências de interface e estado da sessão administrativa no navegador.
- Administração usa File System Access API para selecionar uma pasta local e gravar o catálogo e arquivos de vídeo.
- A senha administrativa é validada no cliente por derivação/hash; não há autenticação server-side.

## Fluxo de administração

1. Abrir a biblioteca em Chrome/Edge desktop.
2. Solicitar acesso administrativo.
3. Selecionar a pasta da biblioteca.
4. Criar/editar/excluir temas, subtemas e vídeos.
5. Gravar catálogo e arquivos na pasta selecionada.

## Conteúdo e assets

O catálogo inicial referencia `arquivos/videos/aplicacao-de-desconto.mp4`. Os outros doze MP4s da pasta de origem foram preservados no repositório, mas não constam do catálogo atual.

## Limites e segurança

- Não existe backend ou sincronização centralizada identificada.
- A senha administrativa e a lógica de autorização estão no HTML/JavaScript do cliente; não representam proteção forte contra um usuário que tenha acesso aos arquivos.
- A seleção de pasta é concedida pelo navegador e permanece vinculada ao perfil/dispositivo.
- O vídeo principal tem 117.901.589 bytes e excede o limite de 100 MB do GitHub para arquivos Git convencionais. O original permanece no Google Drive e é referenciado em `docs/ASSETS_EXTERNOS.md`.
