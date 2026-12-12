# Project Context — Biblioteca de Treinamento

## Objetivo

Aplicação web local para organizar materiais de treinamento por temas, subtemas e conteúdos multimídia.

## Arquitetura

Aplicação estática em HTML, CSS e JavaScript. O catálogo é incorporado no HTML; a administração utiliza a File System Access API e o estado de sessão é mantido no navegador. Não há backend ou banco remoto nesta versão pública.

## Publicação pública

O catálogo inicial foi esvaziado e os vídeos e procedimentos corporativos foram removidos. A aplicação utiliza apenas dados sintéticos. A conta administrativa de demonstração existe somente para testar a interface local.

## Limites e segurança

A permissão de pasta é concedida pelo navegador e não equivale a autorização multiusuário. A senha é verificada no cliente e não constitui autenticação server-side. Não utilize esta aplicação como sistema corporativo compartilhado sem backend, controle de acesso no servidor, persistência centralizada e auditoria.
