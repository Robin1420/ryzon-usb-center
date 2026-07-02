# RYZON USB CENTER

Base profesional inicial del proyecto con Tauri + React + TypeScript y controles automáticos desde el primer día.

## Comandos clave

- `npm run dev`: desarrollo frontend.
- `npm run test`: Vitest en modo interactivo.
- `npm run verify:web`: formato, lint, typecheck, arquitectura y pruebas del frontend.
- `npm run verify:native`: prerequisitos Rust, `cargo fmt` y `cargo clippy`.
- `npm run verify`: compuerta completa web + nativa.
- `npm run tauri build -- --debug`: build portable con Cargo/Tauri usando la ruta de Rust aunque la terminal no se haya reiniciado.

## Controles automáticos activos

- ESLint con reglas de TypeScript estricto, accesibilidad y refresh seguro.
- Prettier con orden consistente para clases Tailwind.
- TypeScript con alias, `strict`, `noUncheckedIndexedAccess` y `exactOptionalPropertyTypes`.
- Verificador de arquitectura que bloquea cruces entre features, imports desde `shared` hacia capas superiores y quiebres de flujo por capas.
- Vitest con cobertura.
- GitHub Actions para repetir la compuerta web en cada push y pull request.
- Wrappers para inyectar `~/.cargo/bin` automáticamente en scripts nativos.

## Estructura base

```txt
src/
  app/
  features/
    launcher/
      application/
      domain/
      presentation/
  shared/
    styles/
    ui/
    utils/
tools/
src-tauri/
usb-root/
```

## Launcher MVP

- `src-tauri/src/launcher.rs` carga la configuración JSON desde una raíz portable verificada.
- `src/features/launcher` renderiza búsqueda, filtros por categoría, estados y apertura segura.
- `usb-root/` simula la memoria USB durante desarrollo con `_system/config/launcher.json`.
