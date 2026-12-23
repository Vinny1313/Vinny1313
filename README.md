<p align="center">
  <img src="./assets/banner.webp" alt="Vinícius Gomes, Desenvolvedor Full Stack. Sistemas web, do banco de dados à tela" width="100%"/>
</p>

<h1 align="center">Olá, eu sou o Vinícius (Vinny)</h1>

<p align="center">
  <b>Desenvolvedor Full Stack</b> em Manaus, com dois anos de TI em um hospital oncológico.<br/>
  Estudo Engenharia da Computação na UniNorte, com conclusão prevista para 2027.<br/>
  Gosto de traduzir necessidades reais em soluções técnicas, do servidor à interface.
</p>

<p align="center">
  <a href="https://landing-vinicius.vercel.app"><img src="https://img.shields.io/badge/Site-0066FF?style=for-the-badge" alt="Site"/></a>
  <a href="https://www.linkedin.com/in/viniciusgomesdev/"><img src="https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="mailto:vinnygomes0808@gmail.com"><img src="https://img.shields.io/badge/Email-000000?style=for-the-badge" alt="Email"/></a>
  <a href="https://landing-vinicius.vercel.app/en"><img src="https://img.shields.io/badge/In_English-000000?style=for-the-badge" alt="In English"/></a>
</p>

## Projeto em destaque

<p>
<a href="https://github.com/Vinny1313/casa-forte-pdv">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/casa-forte-logo-escuro.png"/>
    <img src="./assets/casa-forte-logo-claro.png" alt="Casa Forte PDV" height="44"/>
  </picture>
</a>
</p>

Sistema de balcão para uma loja de materiais de construção: venda, estoque e fiado no mesmo lugar. Em loja de bairro, o dono perde o controle de quem levou o quê e de quanto cada cliente deve.

<p>
<a href="https://landing-vinicius.vercel.app/projetos/casa-forte">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/casa-forte-balcao-escuro.png"/>
    <img src="./assets/casa-forte-balcao-claro.png" alt="Tela de venda do Casa Forte, com três produtos no carrinho e venda a prazo para um cliente" width="100%"/>
  </picture>
</a>
</p>

| O risco na loja | Como o sistema resolve | O resultado |
|---|---|---|
| Vários caixas vendem o último saco ao mesmo tempo | A venda trava o produto no banco até terminar (`SELECT … FOR UPDATE`) | 8 caixas disputam 5 sacos, e passam exatamente 5 vendas |
| Clique duplo ou queda de internet no meio da venda | Cada operação leva uma chave única (idempotência) | O pedido repetido devolve a venda já gravada, sem duplicar |
| Centavos que não batem em 7,5 metros de fio | Valores exatos no banco (`NUMERIC`) e contas em inteiros na tela | 7,5 m a R$ 1,99 dão R$ 14,93 |

[![Testes](https://github.com/Vinny1313/casa-forte-pdv/actions/workflows/ci.yml/badge.svg)](https://github.com/Vinny1313/casa-forte-pdv/actions/workflows/ci.yml) São 223 testes no back-end, rodados a cada envio de código.

**Feito com:** Python, FastAPI, PostgreSQL, Next.js e Docker. Projeto de dezembro de 2026, para um desafio técnico, com apoio do Claude Code. As decisões de escopo e de visual foram minhas.

[Ver o código](https://github.com/Vinny1313/casa-forte-pdv) · [Estudo de caso](https://landing-vinicius.vercel.app/projetos/casa-forte) · [Decisões de arquitetura](https://github.com/Vinny1313/casa-forte-pdv/blob/main/docs/arquitetura/decisoes.md)

## Outros projetos

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Vinny1313/checkpoint"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/checkpoint-logo-escuro.png"/><img src="./assets/checkpoint-logo-claro.png" alt="Checkpoint" height="28"/></picture></a>
      <br/><br/>
      Registro de ponto pelo navegador, com comprovante em PDF. Em desenvolvimento.
      <br/><br/>
      <b>Por dentro:</b> o próprio banco calcula a distância até a empresa e recusa o ponto batido fora do raio permitido.
      <br/><br/>
      Next.js, TypeScript, Supabase
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Vinny1313/orei"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/orei-logo-escuro.png"/><img src="./assets/orei-logo-claro.png" alt="O Rei Mandou" height="28"/></picture></a>
      <br/><br/>
      Ficha de RPG digital: crie personagens, role dados e jogue em campanha. <a href="https://orei-one.vercel.app">Abrir o site</a>
      <br/><br/>
      <b>Por dentro:</b> 27 regras de acesso no banco definem quem pode ver e editar cada ficha e campanha.
      <br/><br/>
      React, TypeScript, Supabase
    </td>
  </tr>
</table>

Menores: [Pontobot](https://github.com/Vinny1313/pontobot), bot de Discord em Python que registra a jornada da equipe em uma planilha, e [Starter Kit](https://github.com/Vinny1313/starter-kit), que sobe Next.js, NestJS e PostgreSQL juntos com Docker.

## Experiência

**Estagiário de TI na FCECON**, hospital oncológico de Manaus. Dezembro de 2024 a dezembro de 2026.

- Desenvolvi a intranet de documentos e normas, em uso pelos setores, com 249 testes automatizados.
- Preparei mais de 100 computadores para a chegada do novo sistema hospitalar.
- Atendi mais de 20 chamados por dia e treinei 4 novos colaboradores da equipe.

## Pesquisa

**[SIGMA: monitoramento de redes hospitalares, com proteção dos dados enviados à IA](https://revistatopicos.com.br/artigos/sigma-monitoramento-ativo-e-auditavel-de-redes-hospitalares-com-anonimizacao-de-dados-enviados-a-ia-avaliacao-em-bancada)**. Artigo na Revista Tópicos, dezembro de 2026, feito em equipe no meu TCC.

Em laboratório, os 30 alertas do teste chegaram ao painel em menos de 5 segundos, e nenhum dos 41 dados sensíveis saiu do sistema.

## Tecnologias, e onde usei

| Área | Tecnologias | Onde ver |
|---|---|---|
| Front-end | React, Next.js, TypeScript, Tailwind CSS | Casa Forte, OREI, Checkpoint |
| Back-end | Python, FastAPI, Node.js, PHP, APIs REST | Casa Forte, Starter Kit, intranet da FCECON |
| Banco de dados | PostgreSQL, Supabase, SQLite | Casa Forte, OREI, Checkpoint, intranet da FCECON |
| Testes e entrega | pytest, Docker, GitHub Actions | Casa Forte |
| Infraestrutura | Windows Server, Proxmox, Zabbix, GLPI | FCECON |

## Reconhecimentos

- **Discente Destaque**, por desempenho acadêmico. UniNorte, agosto de 2026.
- **Embaixador Estudantil do Google**, 2026.

<p align="center">
  Quer saber mais sobre um projeto? <a href="https://www.linkedin.com/in/viniciusgomesdev/">Me chame no LinkedIn</a>.
</p>

<p align="center">
  <a href="https://landing-vinicius.vercel.app">
    <img src="./assets/globo.webp" alt="Globo em linhas girando, com um ponto azul em órbita. Abre o meu site" width="100%"/>
  </a>
</p>
