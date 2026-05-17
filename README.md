# linkers-ios-ci-workflows

Workflows de GitHub Actions reutilizables y centralizados para todos los proyectos iOS de la organización.

## Workflows disponibles

| Workflow | Propósito |
|---|---|
| `reusable-label-check.yml` | Valida que la PR tenga exactamente un label de release |
| `reusable-ios-build.yml` | Compila un scheme Xcode, ejecuta tests y opcionalmente SwiftLint |
| `reusable-ios-release.yml` | Calcula el siguiente semver, crea el tag y el GitHub Release |
| `reusable-ios-publish.yml` | Genera un XCFramework (device + simulator) y lo sube al Release |

## Cómo consumirlos

En el archivo `.github/workflows/pr-checks.yml` de tu proyecto:

```yaml
jobs:
  label-check:
    uses: ChrisCorrea94/linkers-ios-ci-workflows/.github/workflows/reusable-label-check.yml@v1

  build-check:
    needs: label-check
    uses: ChrisCorrea94/linkers-ios-ci-workflows/.github/workflows/reusable-ios-build.yml@v1
    with:
      scheme: NetworkKit
      run-tests: true
      run-lint: true
```

En `.github/workflows/release.yml`:

```yaml
jobs:
  label-check:
    uses: ChrisCorrea94/linkers-ios-ci-workflows/.github/workflows/reusable-label-check.yml@v1

  release:
    needs: label-check
    uses: ChrisCorrea94/linkers-ios-ci-workflows/.github/workflows/reusable-ios-release.yml@v1
    with:
      bump: ${{ needs.label-check.outputs.bump }}
    secrets:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  publish:
    needs: release
    uses: ChrisCorrea94/linkers-ios-ci-workflows/.github/workflows/reusable-ios-publish.yml@v1
    with:
      scheme: NetworkKit
      version: ${{ needs.release.outputs.version }}
    secrets:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Labels requeridos

| Label | Bump | Cuándo usarlo |
|---|---|---|
| `💥 Major` | `x.0.0` | Cambio que rompe compatibilidad |
| `✨ Minor` | `0.x.0` | Funcionalidad nueva compatible |
| `🐛 Patch` | `0.0.x` | Bug fix, ajuste interno, docs |

## Inputs del workflow de build

| Input | Tipo | Default | Descripción |
|---|---|---|---|
| `scheme` | string | — | Scheme Xcode a compilar (requerido) |
| `run-tests` | boolean | `true` | Ejecutar unit tests |
| `run-lint` | boolean | `false` | Ejecutar SwiftLint |
| `destination` | string | `platform=iOS Simulator,name=iPhone 16` | Destination de xcodebuild |

## Publish: XCFramework

El workflow `reusable-ios-publish.yml` genera un XCFramework con soporte para **device** (arm64) y **simulator** (arm64 + x86_64), lo comprime en `.zip` e imprime el checksum SHA-256 para usarlo en un `Package.swift` con target binario:

```swift
.binaryTarget(
    name: "NetworkKit",
    url: "https://github.com/tu-org/tu-repo/releases/download/v1.2.0/NetworkKit.xcframework.zip",
    checksum: "<checksum del log del workflow>"
)
```

## Versionado

Este repo se versiona a sí mismo usando los mismos workflows.
Los consumers deben pinear a un tag (`@v1`) para recibir cambios de forma deliberada.
