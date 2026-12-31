<div align="center">

<img src="./assets/banner.svg" alt="Fogos de Réveillon 2027 — Cia da Sec" width="100%">

<br>

[![Versão](https://img.shields.io/badge/versão-v1.1.0-e8bd70?style=for-the-badge)](https://github.com/ciadasec/Fogos-Reveillon-2027)
[![Licença MIT](https://img.shields.io/badge/licença-MIT-22c55e?style=for-the-badge)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=for-the-badge&logo=html5&logoColor=white)](index.html)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](index.html)

**Uma praia animada, uma contagem regressiva e um show de fogos para celebrar 2027.**

### [Abrir a experiência ao vivo → anonovo.webatlas.com.br](https://anonovo.webatlas.com.br/)

Sem cadastro · Sem instalação · Gratuito · Código aberto

</div>

## Sobre

Fogos de Réveillon 2027 é uma experiência visual gratuita para colocar na TV durante a virada do ano. Uma praia noturna animada ocupa a tela enquanto o relógio conta o tempo até 1º de janeiro de 2027. À meia-noite, o cenário se transforma em um show de fogos de artifício com efeitos de luz, fumaça, reflexos na água e áudio sintetizado.

O objetivo é simples: abrir um endereço no navegador e aproveitar a festa, sem configurar servidor, conta ou aplicativo.

## Como usar na TV

1. Abra **[anonovo.webatlas.com.br](https://anonovo.webatlas.com.br/)** no navegador da Smart TV.
2. Pressione **OK** (ou Enter) para tentar ativar o áudio e o modo tela cheia.
3. Deixe a página aberta. Use o relógio e o fuso horário corretos do dispositivo.
4. Na meia-noite local, a comemoração começa automaticamente.

> É necessário um navegador com HTML5 Canvas e JavaScript. A compatibilidade depende do modelo e da versão do navegador da TV. Dispositivos sem navegador compatível, como alguns modelos Roku, não são suportados diretamente.

### Testar antes da virada

- No computador, pressione **E** para iniciar um ensaio de 10 segundos.
- No celular, gire para o modo paisagem e toque cinco vezes na contagem.
- O ensaio retorna à contagem real depois de aproximadamente 40 segundos, caso a meia-noite ainda não tenha chegado.

Por padrão, o modo TV limita a resolução interna a 960 × 540, a praia a 12 quadros/s e a celebração a 24 quadros/s. Para computadores mais potentes, use `?q=ultra` no endereço.

O áudio pode exigir uma interação do usuário; navegadores podem restringir reprodução automática, tela cheia e bloqueio de suspensão.

## O que tem na experiência

| Recurso | Descrição |
| :--- | :--- |
| Contagem regressiva | Usa o horário local do aparelho, sem depender de servidor. |
| Praia animada | Céu com nuvens que reagem à cor dos fogos, mar, areia e reflexos em Canvas. |
| Fogos de artifício | Partículas, rastros, fumaça, clarões e coreografias. |
| Áudio | Efeitos sonoros procedurais com Web Audio API, sem arquivos de música. |
| Interação | Após a virada, toque no céu para lançar fogos e mantenha pressionado para o espetáculo final. |
| Desempenho | Limite de partículas e ajuste dinâmico de carga de renderização. |

## Rodar e hospedar

O site não usa backend, banco de dados, framework ou processo de build.

```bash
git clone https://github.com/ciadasec/Fogos-Reveillon-2027.git
cd Fogos-Reveillon-2027
python -m http.server 8080
```

Abra `http://localhost:8080` no navegador. Também é possível abrir diretamente o `index.html`, embora alguns recursos de navegador possam exigir HTTPS ou localhost.

Para usar em outro site, publique o `index.html` e o `favicon.svg` na raiz de uma hospedagem estática (GitHub Pages, Vercel ou Cloudflare Pages). As fontes do Google são a única dependência externa visual e possuem alternativas locais de fonte.

## Estrutura

```text
Fogos-Reveillon-2027/
├── index.html        # Experiência completa: HTML, CSS e JavaScript
├── favicon.svg       # Identidade visual do site
├── assets/
│   └── banner.svg    # Apresentação do projeto
├── LICENSE           # Licença MIT
└── README.md
```

## Contribuir

Encontrou um bug ou quer melhorar a experiência em televisões? Abra uma [issue](https://github.com/ciadasec/Fogos-Reveillon-2027/issues) informando o navegador, dispositivo e passos para reproduzir. Pull requests são bem-vindos.

## Licença

Distribuído sob a [licença MIT](LICENSE). Você pode usar, copiar, modificar e distribuir o projeto, preservando o aviso de direitos autorais e a licença.

---

<div align="center">

<img src="./favicon.svg" alt="Ícone Fogos de Réveillon" width="64">

### Uma virada inesquecível, em qualquer tela compatível.

[![ABRIR NA TV](https://img.shields.io/badge/ABRIR_NA_TV-webatlas.com.br-E8BD70?style=for-the-badge&logo=googlechrome&logoColor=white)](https://webatlas.com.br/)
[![BAIXAR ZIP](https://img.shields.io/badge/BAIXAR_ZIP-v1.0.0-172039?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ciadasec/Fogos-Reveillon-2027/archive/refs/tags/v1.0.0.zip)

[![GitHub Stars](https://img.shields.io/github/stars/ciadasec/Fogos-Reveillon-2027?style=flat-square&color=e8bd70)](https://github.com/ciadasec/Fogos-Reveillon-2027/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ciadasec/Fogos-Reveillon-2027?style=flat-square&color=758ac3)](https://github.com/ciadasec/Fogos-Reveillon-2027/forks)
[![GitHub Release](https://img.shields.io/github/v/release/ciadasec/Fogos-Reveillon-2027?style=flat-square&color=22c55e)](https://github.com/ciadasec/Fogos-Reveillon-2027/releases/latest)

Se o projeto fez parte da sua virada, deixe uma ⭐ no repositório!

**Desenvolvido por [Cia da Sec](https://github.com/ciadasec)**

[![X](https://img.shields.io/badge/𝕏-CIADASEC-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/CIADASEC)
[![OpenCountdown](https://img.shields.io/badge/OpenCountdown-outro_projeto-172039?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ciadasec/OpenCountdown)
[![LivePix](https://img.shields.io/badge/APOIE_O_PROJETO-LivePix-22c55e?style=for-the-badge&logoColor=white)](https://livepix.gg/ciadasec)

[Réveillon](https://github.com/topics/reveillon) • [Fireworks](https://github.com/topics/fireworks) • [New Year](https://github.com/topics/new-year) • [Canvas](https://github.com/topics/canvas) • [JavaScript](https://github.com/topics/javascript) • [Smart TV](https://github.com/topics/smart-tv) • [Countdown](https://github.com/topics/countdown) • [Open Source](https://github.com/topics/opensource)

<sub>Open source · MIT License · Cia da Sec © 2026</sub>

</div>
