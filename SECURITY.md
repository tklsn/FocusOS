# Segurança

_Please report vulnerabilities privately, in English or Portuguese, using the link below._

## Como relatar

Relate pelo [formulário privado do GitHub](https://github.com/tklsn/FocusOS/security/advisories/new). **Não abra issue, PR nem discussão pública** sobre a falha.

Diga a versão, o sistema, o impacto e como reproduzir. Não envie o seu banco de dados nem tarefas pessoais.

## Versões com suporte

Só a última versão publicada recebe correções de segurança.

## O que é sensível no FocusOS

- **Tarefas, projetos e notas:** ficam em um banco SQLite, sem criptografia, na pasta de dados do app. As cópias feitas antes de atualizar o banco ficam na mesma pasta.
- **Servidor local:** o app desktop roda um servidor em `127.0.0.1`. Uma falha que deixe um site ou outro computador ler ou mudar os dados é vulnerabilidade.
- **Instaladores:** não são assinados com certificado. Baixe-os só da [página de releases](https://github.com/tklsn/FocusOS/releases).
