# Renove Estética Avançada

Site institucional (one-page) para a Renove Estética Avançada, clínica de estética avançada em São Paulo/SP especializada em harmonização facial, depilação a laser e tratamentos corporais.

Construído em HTML, CSS e JavaScript puros — sem frameworks, sem build tools, sem dependências de npm.

## Estrutura

```
renove-estetica-avancada/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

## Seções

- Header fixo com menu mobile (hamburger + painel lateral)
- Hero com imagem de fundo, CTA duplo e indicador de scroll
- Barra de contadores animados (procedimentos, anos de atuação, tecnologias, avaliação média)
- Sobre a clínica + diferenciais
- Tratamentos (Limpeza de Pele Profunda, Harmonização Facial, Depilação a Laser, Tratamentos Corporais)
- Planos (Sessão Avulsa, Pacote 4 Sessões, Pacote Premium 8 Sessões)
- Depoimentos de pacientes
- Horário de funcionamento
- Contato (formulário demo + WhatsApp + endereço)
- Rodapé com redes sociais
- Botão flutuante de WhatsApp

## Tecnologia

- Fontes: Google Fonts (Urbanist para títulos, Inter para texto)
- Animações de entrada via `[data-aos]` + `IntersectionObserver`
- Contadores animados com `requestAnimationFrame`, disparados uma única vez ao entrar em viewport
- Menu mobile com painel lateral deslizante
- Formulário de contato com handler de envio 100% client-side (demonstração, sem backend)
- Paleta de tema clínico-luxuoso (light) via CSS custom properties

## Paleta

| Variável | Cor |
|---|---|
| `--bg` | `#faf7f7` |
| `--bg-alt` | `#f5eeee` |
| `--card` | `#ffffff` |
| `--border` | `#ecdcdc` |
| `--text` | `#2b2020` |
| `--text-muted` | `#7d6a6a` |
| `--accent` | `#b76e79` |
| `--accent-2` | `#2b2020` |

## Como visualizar

Qualquer servidor HTTP estático funciona, por exemplo:

```bash
python3 -m http.server 8310
```

Depois acesse `http://localhost:8310`.
