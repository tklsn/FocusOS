# Como contribuir

_Issues and pull requests are welcome in English or Portuguese._

Issues e PRs em português ou inglês são bem-vindos. Para uma mudança grande, abra uma issue antes. Falha de segurança não vai em issue: veja [SECURITY.md](SECURITY.md).

O FocusOS é opinativo por escolha. Antes de propor uma funcionalidade, leia a [Filosofia](README.md#filosofia). O que já está planejado fica nos [tickets](.scratch/focusos/issues/), e as decisões de arquitetura, em [docs/adr](docs/adr/).

## Preparar o ambiente

Você precisa do Node 24 e do pnpm. Os comandos estão em [Desenvolvimento](README.md#desenvolvimento).

## Antes de abrir um PR

```bash
pnpm test && pnpm lint && pnpm fmt:check && pnpm build
```

O CI roda o mesmo em cada PR. Correção de bug vem com um teste que falha sem ela. Mudou o banco? Gere a migration com `pnpm db:generate`.

Não use tarefas pessoais reais em testes, issues ou capturas de tela.

## Commits

Usamos [Conventional Commits](https://www.conventionalcommits.org/pt-br/), porque a versão e o changelog saem deles: `feat:` para funcionalidade, `fix:` para correção, `docs:`, `refactor:`, `test:` e `chore:` para o resto, e `!` depois do tipo quando a mudança é incompatível.

Não mude a versão nem o `CHANGELOG.md`: isso acontece no [release](README.md#lançar-uma-versão).

## Licença

Ao contribuir, você concorda que sua contribuição seja distribuída sob a licença [AGPL-3.0](LICENSE) do projeto.
