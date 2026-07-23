[README (1).md](https://github.com/user-attachments/files/30321650/README.1.md)

# Painel Hospitalar — Analytics Dashboard

Painel interativo de dados hospitalares, inspirado no estilo de relatórios do Power BI, construído em HTML, CSS e JavaScript com Chart.js. Projeto desenvolvido como peça de portfólio para demonstrar habilidades em visualização de dados e storytelling analítico.

> **Aviso:** todos os dados exibidos são simulados/fictícios, gerados apenas para fins de demonstração. Nenhuma informação real de pacientes é utilizada.

## Sobre o projeto

Este projeto simula um sistema de Business Intelligence hospitalar com 3 telas de análise, navegáveis por uma barra lateral, no estilo de relatórios paginados do Power BI:

- **Visão Geral**: KPIs gerais (internações, ocupação, tempo médio de internação, altas), tendência de internações vs. altas, status dos pacientes, volume por departamento e origem dos atendimentos.
- **Ocupação de Leitos**: mapa visual de leitos por ala, taxa de ocupação por unidade e tendência de ocupação nas últimas 12 semanas.
- **Perfil Clínico**: principais diagnósticos, distribuição por faixa etária, distribuição por gênero e tabela de pacientes em estado crítico.

## Demonstração

Abra o arquivo `dashboard_hospitalar.html` diretamente no navegador. Não é necessário instalar nada nem rodar servidor — a única dependência externa é o Chart.js, carregado via CDN.

## Tecnologias utilizadas

- **HTML5** — estrutura do painel
- **CSS3** — layout responsivo e tema escuro (dark mode)
- **JavaScript (Vanilla)** — navegação entre telas e geração dos dados simulados
- **Chart.js** — biblioteca de gráficos (linhas, barras, rosca, área polar)

## Estrutura do repositório

```
painel-hospitalar/
├── dashboard_hospitalar.html   → aplicação completa (self-contained)
├── README.md                   → este arquivo
└── assets/                     → capturas de tela (opcional)
```

## Como executar localmente

```bash
git clone https://github.com/seu-usuario/painel-hospitalar.git
cd painel-hospitalar
```

Depois é só abrir o `dashboard_hospitalar.html` no navegador (duplo clique ou extensão de live server).

## Capturas de tela

*Adicione aqui prints das 3 telas antes de subir para o GitHub:*

```
![Visão Geral](assets/screenshot-visao-geral.png)
![Ocupação de Leitos](assets/screenshot-ocupacao.png)
![Perfil Clínico](assets/screenshot-perfil-clinico.png)
```

## Destaques técnicos

- Tema escuro com paleta própria (tons de azul-marinho, ciano e âmbar), fugindo dos padrões genéricos de dashboards em preto/verde.
- Mapa de leitos construído dinamicamente via JavaScript, simulando ocupação por ala hospitalar.
- Totalmente responsivo, com adaptação da barra lateral para telas menores.
- Zero dependências de build — um único arquivo HTML pronto para uso.

## Autor

**Gabriel Castro**
Projeto de portfólio — Análise e Visualização de Dados

## Licença

Este projeto é distribuído para fins de estudo e portfólio. Sinta-se livre para utilizá-lo como referência, dando os devidos créditos.
