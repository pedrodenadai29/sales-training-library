# Biblioteca de Treinamento Comercial — Demonstração

![HTML](https://img.shields.io/badge/HTML-16324F?style=flat-square) ![CSS](https://img.shields.io/badge/CSS-096B66?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-365B89?style=flat-square)

**Demonstração:** Aplicação web local; catálogo inicial vazio para inclusão de materiais autorizados.

[English](README.md) · [GitHub Actions](https://github.com/pedrodenadai29/sales-training-library/actions)

## Visão geral

Aplicação web local para organizar conteúdos de treinamento por temas, subtemas e vídeos. Esta versão pública demonstra a interface e os recursos administrativos sem distribuir procedimentos, vídeos ou materiais comerciais internos.

## Exemplo ilustrativo

A biblioteca organiza vídeos curtos por tarefa para que o vendedor encontre um procedimento durante o atendimento. Uma mesma dúvida pode ter respostas diferentes conforme o alcance da operação.

| Situação | Como interpretar |
| --- | --- |
| Desconto em uma peça | Pedidos → Descontos → Aplicar desconto ao item. |
| Desconto em todo o pedido | Pedidos → Descontos → Aplicar desconto ao cabeçalho. |

## Como montar uma trilha de consulta rápida?

1. Na administração local, escolha a pasta de armazenamento. Crie um tema como **Pedidos** e um subtema como **Descontos**.
2. Adicione um vídeo autorizado sobre uma tarefa específica. Na área de consulta, pesquise pelo assunto ou navegue pela sequência tema, subtema e vídeo.
3. Teste a reprodução no navegador de destino. O catálogo começa vazio e depende do conteúdo e das permissões da pasta escolhida.

## Fluxo de trabalho

```mermaid
flowchart TD
    A["Tema"] --> B["Subtema"]
    B --> D["Vídeo"]
    C["Busca"] --> D
    E["Pasta local"] --> D
```

**Para explorar o código** · [treinamento.html](treinamento.html)

## Demonstração visual

![Prévia real da aplicação](docs/demo-preview.jpg)

Biblioteca demonstrativa em seu estado inicial vazio; materiais internos não fazem parte da publicação.

## Funcionalidades

- Navegação por temas e subtemas e pesquisa de conteúdo.
- Exibição de vídeos e materiais adicionados pelo próprio usuário.
- Interface responsiva e tema claro/escuro.
- Administração local para criar, editar e excluir temas, subtemas e vídeos.
- Seleção de pasta local para gravar catálogo e arquivos.
- Sessão administrativa com expiração por inatividade e verificação por hash.

## Execução

Abra `treinamento.html` em navegador moderno. Para administração e seleção de pasta, utilize Chrome ou Edge em contexto seguro (`localhost` ou HTTPS). Alternativamente:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000/treinamento.html`.

## Acesso de demonstração

- Usuário: `demo`
- Senha: `demo`

A credencial é exclusivamente local e serve apenas para demonstrar a interface. Não reutilize em sistemas corporativos.

## Conteúdo e segurança

O catálogo inicial está vazio. Vídeos, apresentações, scripts de vendas, preços, descontos, dados de clientes e materiais internos foram removidos da publicação. Adicione somente conteúdo que você tenha autorização para divulgar. A permissão de pasta é concedida pelo navegador e não representa autorização corporativa multiusuário.

## Estrutura

- `treinamento.html`: aplicação, catálogo inicial vazio e lógica administrativa.
- `arquivos/videos/`: diretório local sugerido para vídeos adicionados pelo usuário.
- `docs/ASSETS_EXTERNOS.md`: política de publicação de materiais.
