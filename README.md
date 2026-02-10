# Bootstrap Basics

Primeiros passos com Bootstrap 5: grid, componentes e utilitários.

## Instalação

CSS no `<head>`:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css">
```

JavaScript antes do `</body>` (necessário para o menu mobile, modais e dropdowns):

```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

## Grid

O grid tem 12 colunas e se adapta ao tamanho da tela:

| Classe | Tela |
|---|---|
| `col-12` | todas |
| `col-md-6` | a partir de 768px |
| `col-lg-4` | a partir de 992px |

`col-12 col-md-6 col-lg-4` = 1 card por linha no celular, 2 no tablet e 3 no desktop.

## Utilitários mais usados

- Espaçamento: `m-3`, `p-4`, `mt-5`, `py-5`
- Texto: `text-center`, `fw-bold`
- Flex: `d-flex`, `justify-content-between`, `align-items-center`

## Exercício

Adicione um quarto card e um rodapé usando as classes `bg-dark`, `text-white` e `py-4`.
