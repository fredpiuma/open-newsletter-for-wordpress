# AGENTS.md

**Open Newsletter** é um fork livre (GPL-2.0-ou-posterior) do plugin WordPress Newsletter 8.9.2: tudo desbloqueado, sem telemetria nem conexões externas. As regras de projeto, a arquitetura e os comandos estão no `CLAUDE.md` local; esta seção versionada define o fluxo de lançamento.

## Versões e releases

Toda melhoria ou correção entregue vira uma versão nova publicada no GitHub. Não termine a tarefa sem o release.

1. Escolha a versão (SemVer): correção → `X.Y.Z+1`; recurso novo ou melhoria → `X.Y+1.0`; quebra de compatibilidade → `X+1.0.0`. Nunca abaixo de 9.2.0 (add-ons do original dependem disso).
2. Atualize a versão em todos estes lugares: cabeçalho `Version:` e `define('NEWSLETTER_VERSION', ...)` em `plugin.php`, `Stable tag` do `readme.txt` (e a entrada no seu `== Changelog ==`), `Project-Id-Version` de `languages/newsletter-pt_BR.po`, e o nome do zip citado no `README.md`, se houver.
3. Acrescente a entrada `## X.Y.Z — AAAA-MM-DD` no topo do `CHANGELOG.md`, em português, dizendo o que mudou para quem usa o plugin.
4. Confira `php -l` nos arquivos PHP alterados.
5. Commit, `git push origin main`, e crie o release com as notas tiradas do CHANGELOG:
   `gh release create vX.Y.Z --title "Open Newsletter X.Y.Z" --notes-file <notas.md> --latest`
   (não anexe arquivos: o workflow `.github/workflows/release.yml` gera e anexa `open-newsletter.zip` e `open-newsletter-X.Y.Z.zip`, com a pasta `newsletter/` dentro).
6. Acompanhe o workflow: `gh run list --workflow release.yml -L 1` e `gh run watch <id> --exit-status`.
7. Confirme: `gh release view vX.Y.Z --json assets -q '.assets[].name'` lista os dois zips, e
   `curl -sIL -o /dev/null -w "%{http_code}" https://github.com/fredpiuma/open-newsletter-for-wordpress/releases/latest/download/open-newsletter.zip` responde `200`.
8. Se o workflow falhar por erro no próprio workflow: corrija na `main` e recrie release e tag
   (`gh release delete vX.Y.Z --yes --cleanup-tag` + `gh release create`), porque o workflow usa o código da tag. Peça confirmação antes de apagar um release.

`tools/build-zip.sh` continua existindo para gerar um zip local de teste; o zip oficial é o do release.
