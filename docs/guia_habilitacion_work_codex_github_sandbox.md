# Guía de habilitación: Work/Codex + GitHub Sandbox en Windows

Esta guía documenta el flujo usado para habilitar una prueba controlada entre Work/Codex y GitHub en un repositorio sandbox de Windows.

## Alcance autorizado

- Repositorio sandbox: `sergiomoreno2019/CONSTRUCTOR_AUTO_SANDBOX`.
- Repositorio real protegido: `sergiomoreno2019/CONSTRUCTOR_AUTO`.
- No se debe tocar ningún otro repositorio.
- No se debe modificar `main` directamente.
- No se debe hacer merge del pull request de prueba.

## Configuración recomendada de GitHub CLI

Usar una carpeta persistente e independiente para la configuración de GitHub CLI:

```powershell
$env:GH_CONFIG_DIR = 'D:\Codex\gh-config-codex'
```

Verificar autenticación:

```powershell
gh auth status
```

Si no hay sesión válida, iniciar login por navegador/device code:

```powershell
gh auth login --hostname github.com --git-protocol https --web --scopes repo,workflow,read:org
```

Cuando GitHub CLI muestre un código, abrir la URL indicada, copiar el código y autorizar el acceso en GitHub.

## Configuración Git aislada opcional

Para evitar tocar la configuración global normal del usuario, se puede usar un archivo de configuración Git aislado:

```powershell
$env:GIT_CONFIG_GLOBAL = 'D:\Codex\gitconfig-codex'
```

Configurar el helper de credenciales manualmente:

```powershell
git config --global --unset-all credential.https://github.com.helper
git config --global credential.https://github.com.helper "!gh auth git-credential"
git config --global --get-all credential.https://github.com.helper
```

En este entorno, la lectura con `git ls-remote` puede fallar por credenciales Schannel de Windows aunque `gh auth status` sea correcto. En ese caso, usar `gh api` evita depender del helper de Git.

## Flujo seguro sin git usando gh api

Este fue el camino que permitió completar la escritura controlada sin usar `git`:

1. Obtener el SHA de `main`:

```powershell
gh api repos/sergiomoreno2019/CONSTRUCTOR_AUTO_SANDBOX/git/ref/heads/main
```

2. Crear una rama desde ese SHA:

```powershell
gh api repos/sergiomoreno2019/CONSTRUCTOR_AUTO_SANDBOX/git/refs --method POST --input -
```

Payload esperado:

```json
{
  "ref": "refs/heads/workcodex/smoke-test-v1",
  "sha": "<sha-de-main>"
}
```

3. Crear un archivo en la rama usando Contents API:

```powershell
gh api repos/sergiomoreno2019/CONSTRUCTOR_AUTO_SANDBOX/contents/SMOKE_TEST_WORK_CODEX.md --method PUT --input -
```

Payload esperado:

```json
{
  "message": "Add smoke test marker",
  "content": "<contenido-base64>",
  "branch": "workcodex/smoke-test-v1"
}
```

4. Abrir un pull request contra `main`:

```powershell
gh api repos/sergiomoreno2019/CONSTRUCTOR_AUTO_SANDBOX/pulls --method POST --input -
```

Payload esperado:

```json
{
  "title": "Add smoke test marker",
  "head": "workcodex/smoke-test-v1",
  "base": "main",
  "body": "Smoke test PR created via GitHub REST API from Codex. No merge requested."
}
```

## Validaciones finales

- Confirmar que `main` conserva el mismo SHA antes y después de la operación.
- Confirmar que el PR apunta desde `workcodex/smoke-test-v1` hacia `main`.
- Confirmar que no se hizo merge.
- Confirmar que no se usó el repositorio real `CONSTRUCTOR_AUTO`.
- Confirmar que no se mostraron tokens en salida ni se guardaron en archivos del repositorio.

## Resultado de la prueba sandbox

La prueba controlada quedó representada por el PR sandbox:

- PR: `https://github.com/sergiomoreno2019/CONSTRUCTOR_AUTO_SANDBOX/pull/1`
- Rama: `workcodex/smoke-test-v1`
- Base: `main`

Este documento acompaña el PR para dejar trazabilidad del procedimiento de habilitación.