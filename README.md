# Vitrine — Releases (apenas binários)

Este repositório guarda **somente os arquivos de distribuição e atualização** do app Vitrine. O código-fonte fica em um repositório privado e não é publicado aqui.

## Arquivos da release

- `Vitrine-win32-x64.zip` — app para Windows (build em pasta).
- `Vitrine-Portable.exe` — app para Windows em arquivo único.
- `Vitrine-Android.apk` — app para Android (Android 8+).
- `latest.json` — manifesto de versão (versão, notas, URLs, tamanho e SHA-256 de cada arquivo).
- `latest.json.sig` — assinatura ECDSA P-256 do manifesto (o app confere com a chave pública embutida antes de atualizar).

## Atualização obrigatória

O app consulta `https://github.com/edemir206/vitrine-releases/releases/latest/download/latest.json`. Quando existe uma versão mais nova, ele bloqueia o uso até ser atualizado. Os arquivos baixados são conferidos pelo SHA-256 do manifesto assinado.

Link da última release: https://github.com/edemir206/vitrine-releases/releases/latest