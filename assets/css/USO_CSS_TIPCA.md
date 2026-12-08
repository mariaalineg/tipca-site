# Uso do CSS compartilhado do TiPCA (v2)

A v2 (dez/2026) unifica a identidade visual. Home, Pesquisa e Equipe já usam este arquivo; as demais páginas continuam com estilo próprio até serem migradas.

## Direção visual

- **Um único roxo**, tirado do logo: `#551375` (`--tipca-violet`).
- **Títulos e interface:** Barlow Semi Condensed, de desenho inspirado em DIN, como o letreiro de painéis elétricos.
- **Texto corrido:** Source Serif 4, serifa de leitura acadêmica.
- **Âmbar** (`--tipca-amber`) só em gráficos e indicadores; para texto use `--tipca-amber-text`.
- Conteúdo organizado em listas com fios, não em grades de cards iguais.
- Rótulos em caixa alta, numeração em itens que não são sequência e setas "→" no fim de links ficam fora.

## Cabeçalho mínimo

Use URLs absolutas. Funcionam tanto no GitHub Pages quanto colando o código em "Incorporar código" no Google Sites.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Semi+Condensed:wght@400;500;600;700&family=Source+Serif+4:ital,opsz,wght@0,8..60,400;0,8..60,600;1,8..60,400&display=swap">
<link rel="stylesheet" href="https://mariaalineg.github.io/tipca-site/assets/css/tipca.css">
```

## Exemplo de página interna

```html
<main class="tipca-container">
  <header class="tipca-page-header">
    <a class="tipca-crumb" href="https://mariaalineg.github.io/tipca-site/home/">TiPCA Lab</a>
    <h1>Título da página</h1>
    <p>Descrição breve e objetiva.</p>
  </header>

  <section class="tipca-section">
    <div class="tipca-section-head">
      <h2>Seção</h2>
      <p>Uma frase que explica a seção.</p>
    </div>
    <ul class="tipca-list">
      <li><a href="#"><h3>Item</h3><p>Descrição.</p></a></li>
      <li><a href="#"><h3>Item</h3><p>Descrição.</p></a></li>
    </ul>
  </section>
</main>
```

## Classes principais

- `.tipca-container`, `.tipca-section`, `.tipca-section-head`, `.tipca-lead`: estrutura e ritmo.
- `.tipca-page-header`, `.tipca-crumb`: cabeçalho de página interna.
- `.tipca-list` (duas colunas) e `.tipca-list--single`: itens separados por fios; `.tipca-list-mark` para o ícone circular.
- `.tipca-button-primary`, `.tipca-button-secondary`, `.tipca-link`: ações.
- `.tipca-status` + `.tipca-led` (`--on`, `--off`): aviso de situação (ex.: PIC aberto ou encerrado).
- `.tipca-panel` + `.tipca-on-dark`: bloco escuro de destaque. Use no máximo um por página.
- `.tipca-timeline` (`li.is-past`, `li.is-next`): agenda com datas.
- `.tipca-person-card`, `.tipca-avatar`, `.tipca-person-name`, `.tipca-meta`, `.tipca-tag`: pessoas.
- `.tipca-research-line`: nome da linha de pesquisa dentro de um texto.
- `.tipca-footer`: rodapé.
- Classes da v1 (`.tipca-card`, `.tipca-badge`, `.tipca-banner`, `.tipca-kicker`, `.tipca-grid-2/3`...) continuam funcionando, já no novo visual.

## Migração das demais páginas

1. Troque o `<style>` local pelo cabeçalho mínimo acima.
2. Reescreva a estrutura com as classes `tipca-*`.
3. Mantenha no `<style>` local só o que for exclusivo da página.
4. Teste no GitHub Pages e no Google Sites, no celular. **A altura da página muda: ajuste a altura do bloco incorporado no Google Sites.**
